# PCG 执行逻辑深度分析：从代码到设计意图


## 第一部分：Editor-time 执行详解

### 执行流程追踪

#### 步骤 1：用户操作 → GenerateInternal()

**代码位置**：`PCGComponent.cpp` 

```cpp
FPCGTaskId UPCGComponent::GenerateInternal(
    bool bForce,
    EPCGHiGenGrid Grid,
    EPCGComponentGenerationTrigger RequestedGenerationTrigger,
    const TArray<FPCGTaskId>& Dependencies
)
{
    // 门槛检查 1：是否已在生成中？防止重入
    if (IsGenerating())
    {
        return InvalidPCGTaskId;
    }
    
    // 门槛检查 2：Subsystem 是否存在？
    if (!GetSubsystem())
    {
        return InvalidPCGTaskId;
    }
    
    // 门槛检查 3：是否应该生成？
    if (!ShouldGenerate(bForce, RequestedGenerationTrigger))
    {
        return InvalidPCGTaskId;
    }
    
    // 关键决策点：是否将关卷标记为脏？
    // Modify(true)  → 关卷脏  → 生成资源会保存
    // Modify(false) → 关卷干净 → 生成资源不保存
    Modify(!IsInPreviewMode());
    
    // 初始化执行状态
    bProceduralInstancesInUse = false;
    
    // 核心：向 Subsystem 调度任务
    CurrentGenerationTask = GetSubsystem()->ScheduleComponent(
        this,      // PCG 组件
        Grid,      // 网格配置
        bForce,    // 强制重新生成
        Dependencies  // 依赖的任务
    );
    
    if (CurrentGenerationTask != InvalidPCGTaskId)
    {
        // 清空上次执行的输出
        ClearPerPinGeneratedOutput();
        
        // 广播"开始生成"信号
        OnPCGGraphStartGeneratingDelegate.Broadcast(this);
    }
    
    return CurrentGenerationTask;
}
```

**逻辑流程图**：
```
GenerateInternal()
    ↓
[IsGenerating()?] ──Yes→ 返回 InvalidPCGTaskId（保护）
    ↓ No
[GetSubsystem()?] ──No→ 返回 InvalidPCGTaskId（保护）
    ↓ Yes
[ShouldGenerate()?] ──No→ 返回 InvalidPCGTaskId（有条件跳过）
    ↓ Yes
Modify(!IsInPreviewMode())  ← 高明的单行代码：控制保存策略
    ↓
ScheduleComponent()  ← 向任务系统提交
    ↓
[成功?] ──Yes→ ClearPerPinGeneratedOutput() + 广播信号
    ↓ No
    返回 InvalidPCGTaskId
```

**关键洞察**：
1. **三层保护机制**：IsGenerating / GetSubsystem / ShouldGenerate
   - 防止：重入、系统不存在、不必要的重复生成
2. **Modify() 的妙处**：单行代码控制持久化政策
   - 不需要 if-else，仅需布尔参数
   - Preview 模式 → Modify(false) → 不脏关卷
   - Normal 模式 → Modify(true) → 脏关卷 → 保存时持久化

---

#### 步骤 2：ShouldGenerate() 中的条件逻辑

**代码位置**：`PCGComponent.cpp` Line 452

```cpp
bool UPCGComponent::ShouldGenerate(
    bool bForce,
    EPCGComponentGenerationTrigger RequestedGenerationTrigger
) const
{
    // 分支 1: Runtime 触发请求
    const bool bShouldGenerate = (RequestedGenerationTrigger == 
        EPCGComponentGenerationTrigger::GenerateAtRuntime);
    
    if (!bShouldGenerate)  // 这是 Editor-time（Not Runtime）
    {
        // 编辑器特殊逻辑：可以跳过不必要的生成
        
        // 条件 A：如果已在生成中，不能再次生成
        if (IsGenerating())
        {
            return false;
        }
        
        // 条件 B：如果强制生成，则必须生成
        if (bForce)
        {
            return true;
        }
        
        // 条件 C：如果没脏且已生成过，则可以跳过
        // 这就是为什么用户改了张参数后点"Generate"会很快：
        // 因为如果只改了一个地方，只需要重新生成受影响的节点
        if (!bDirty && bGenerated)
        {
            return false;  // 跳过重复生成
        }
    }
    
    return bShouldGenerate;
}
```

**逻辑决策树**：
```
ShouldGenerate(bForce, Trigger)?
    │
    ├─ Trigger == GenerateAtRuntime?
    │   │
    │   ├─Yes → return true
    │   │       (Runtime 系统决定是否真正生成，不在这拦截)
    │   │
    │   └─No (Editor-time)
    │       │
    │       ├─ IsGenerating()? → return false (没完成呢，别催)
    │       ├─ bForce? → return true (用户强制要求，就生)
    │       └─ !bDirty AND bGenerated? → return false (智能跳过)
    │
    └─ return bShouldGenerate
```

**性能优化的体现**：
```
情景 A：用户仅修改了某个节点的参数
  bDirty = true（标记脏）
  → ShouldGenerate() = true
  → 整个 Graph 重新执行，但缓存存在
  → 缓存命中的节点被跳过
  → 结果：只有实际受影响的节点被执行

情景 B：用户没做任何修改，又按了一次"Generate"
  bDirty = false / bGenerated = true
  → ShouldGenerate() = false
  → 直接返回，不提交任务
  → 结果：立即返回，零开销
```

---

#### 步骤 3：Graph 执行与缓存查询

**缓存命中过程**（高性能的核心）：

```cpp
// 伪代码，展示缓存工作原理

for (UPCGNode* Node : Graph→GetNodes())
{
    IPCGElement* Element = Node→GetElement();
    
    // 计算输入数据的签名
    FPCGCrc InputCrc;
    for (const FPCGTaggedData& InputData : NodeInputs)
    {
        // CRC 是一个快速哈希函数
        // 对输入数据计算指纹
        InputCrc = ComputeCRC(InputData);
    }
    
    // 计算节点设置的签名
    FPCGCrc SettingsCrc = Node→GetElement()→GetSettingsCrc();
    
    // 构建缓存键
    FCacheKey Key{Node→NodeId, InputCrc, SettingsCrc};
    
    // 查询缓存
    FPCGDataCollection* CachedOutput = Cache→Find(Key);
    
    if (CachedOutput)
    {
        // 缓存命中！跳过执行
        NodeOutput = *CachedOutput;
        SkipNodeExecution();  // 不调用 Element→Execute()
    }
    else
    {
        // 缓存未命中，执行节点
        NodeOutput = Element→Execute(NodeInputs);
        
        // 存入缓存供下次使用
        Cache→Store(Key, NodeOutput);
    }
}
```

**为什么这对编辑很重要？**

场景：一个复杂的建筑 PCG 系统
```
1. "结构生成" 节点   - 耗时 500ms，输出 1000 个支撑点
2. "装饰生成" 节点   - 耗时 200ms，基于支撑点生成装饰
3. "优化节点" 节点   - 耗时 100ms，删除超出边界的对象
```

用户修改了"优化节点"的参数（如边界距离）：
```
方案 A（无缓存）：
  ├─ 重新执行 1（500ms）→ 生成支撑点
  ├─ 重新执行 2（200ms）→ 生成装饰
  ├─ 重新执行 3（新逻辑）→ 应用新的优化
  └─ 总时间：700ms+，用户需要等待

方案 B（有缓存）：
  ├─ 查询缓存 1 ✓ → 直接用之前的 1000 个支撑点
  ├─ 查询缓存 2 ✓ → 直接用之前的装饰
  ├─ 重新执行 3（新逻辑）→ 应用新的优化
  └─ 总时间：~100ms，用户立即看到反馈
```

**这就是为什么设计师会说"PCG 编辑很流畅"的原因。**

---

#### 步骤 4：PostProcessGraph() - 后处理与资源管理

**代码位置**：`PCGComponent.cpp` 

```cpp
void UPCGComponent::PostProcessGraph(
    const FBox& InNewBounds,
    bool bInGenerated,
    FPCGContext* Context
)
{
    // 1. 记录新的生成边界
    LastGeneratedBounds = InNewBounds;
    
    // 2. 标记状态：生成完毕
    bGenerated = true;  // 这是一个关键状态标志
    
    // 3. 清理未被重用的旧资源
    CleanupUnusedManagedResources();
    
    // 4. 处理生成输出数据
    if (GeneratedGraphOutput.TaggedData.Num() > 0)
    {
        // 4.1 数据平坦化（性能优化）
        // 如果某个输出数据没被多个地方使用
        // 则可以"窃取"其内存，转为平坦结构
        bool bDataCanBeStolen = !TaggedData.bIsUsedMultipleTimes;
        if (bDataCanBeStolen && 
            !CVarDisableStealingForFlattenInPostProcessGraph.GetValueOnAnyThread())
        {
            // 例：UPCGPointArrayData → 平坦二进制格式
            // 好处：减少内存碎片，加快序列化/网络传输
            Flatten();
        }
        
        // 4.2 数据格式转换（如果启用 CVar）
        if (CVarConvertToPointDataInPostProcessGraph.GetValueOnAnyThread())
        {
            // 例：UPCGPointArrayData → UPCGPointData
            // 目的：向后兼容性，让老代码也能用新生成的数据
            ConvertPointArrayDataToPointData();
        }
    }
}
```

**状态机的关键**：
```
Before PostProcessGraph:
  bGenerated = false  (可能在清理中，或上次失败)
  NotifyUI("清理中...")
        ↓ (执行完毕)
After PostProcessGraph:
  bGenerated = true
  NotifyUI("完成！")
```

**UI 绑定到 bGenerated 的检查**：
```cpp
// 在 UI 中
if (PCGComponent→bGenerated)
{
    ShowButton("Delete Generated");  // 允许删除
    ShowButton("Delete (Generate Again)");
    DisableButton("Generate");  // 已生成，不需要再按
}
else
{
    ShowButton("Generate");  // 邀请用户生成
    DisableButton("Delete Generated");
}
```

---

### Editor-time 的内存生命周期

```
[用户点击 Generate]
        ↓
GenerateInternal() → ScheduleComponent()
        ↓
[Graph 执行中...缓存查询...]
        ↓
PostProcessGraph()  → bGenerated = true
        ↓
GeneratedResources 存储生成的 Actor/Component
        ├─ 如果 Normal 模式：Modify(true) → 会被 Serialize
        └─ 如果 Preview 模式：Modify(false) → 不会被 Serialize
        ↓
[用户继续编辑其他参数...]
        ↓
[用户点击 Generate 又一次]
        ↓
ShouldGenerate() 检查 CleanupLocal()
        ├─ 遍历 GeneratedResources
        ├─ 对每个资源调用 Release()（标记为未使用）
        ├─ 对每个资源调用 ReleaseIfUnused()（如果确实未使用则删除）
        └─ Destroy() Actor/Component
        ↓
新的 Graph 执行
        ↓
新的 GeneratedResources 替代旧的
        ↓
但缓存不清空！FPCGGraphCache 仍然保留
        └─ 为什么？因为如果下次用户改其他节点
           缓存中的这些执行结果仍然有效
```

**内存清理判断逻辑**（`PCGManagedResource.cpp`）：
```cpp
// Release 有两种模式
bool UPCGManagedResource::Release(bool bHardRelease, ...)
{
    if (bHardRelease)
    {
        // 立即删除，不保留以供重用
        DestroyActor();
        delete this;
        return true;  // 已移除
    }
    else
    {
        // 软释放：只标记为未使用
        bIsMarkedUnused = true;
        // 保留在内存中，以供后续重用
        return false;  // 未移除
    }
}

// 后续清理
bool UPCGManagedResource::ReleaseIfUnused(...)
{
    if (bIsMarkedUnused)
    {
        // 如果确实没被新生成重用，则彻底删除
        return Release(/*bHardRelease=*/true);
    }
    return false;  // 没被删除
}
```

---

## 第二部分：Runtime 执行详解

### Runtime Scheduler 的多层过滤与优先级

#### 约束条件

想象一个大型开放世界：
```
场景：1000 个 PCG 组件分散在地图上
  ├─ 200 个在玩家周围（可见）
  ├─ 500 个在远处（可能很快到达）
  ├─ 300 个在隐藏区域（不可见）

问题：能否一次性生成全部 200 个？
答案：不能！会导致帧率下降
      每个生成任务可能需要 50-100ms
      200 × 50ms = 10 秒的处理时间
      在 60fps 的游戏中意味着严重的卡顿
```

#### 解决方案：多层过滤

```
PCGRuntimeGenScheduler::Tick()
    ↓
Layer 1: 地理过滤（World Streaming）
  ├─ 检查：世界分区是否加载？
  └─ 如果未加载 → 跳过这个组件
    ↓
Layer 2: 距离过滤
  ├─ 检查：距离生成源 > 清理半径？
  └─ 如果是 → 跳过这个组件（早就清理了）
    ↓
Layer 3: 优先级排序
  ├─ 对剩余组件计算 Priority = f(距离, 方向)
  └─ 排序：Priority 高的先生成
    ↓
Layer 4: 并发限制
  ├─ if (当前生成任务数量 >= Max) 
  │    break  // 等待某个任务完成再加入新任务
  ├─ 建议的 Max：16（通过 CVar 配置）
  └─ 为什么 16？因为这样通常能保证每帧 < 16ms 的 PCG 处理
    ↓
执行生成
```

**代码展示**（`PCGRuntimeGenScheduler.cpp`）：

```cpp
void UPCGRuntimeGenScheduler::Tick(...)
{
    // 收集所有 Runtime 组件
    TArray<UPCGComponent*> AllRuntimeComponents = GetAllRuntimeComponents();
    
    // Layer 1 + 2：过滤
    TArray<UPCGComponent*> CandidateComponents;
    for (UPCGComponent* Comp : AllRuntimeComponents)
    {
        // 是否在流配范围内？
        if (!IsWorldPartitionCellLoaded(Comp→GetPosition()))
            continue;  // Layer 1 过滤掉
        
        // 是否距离太远（应该清理）？
        if (IsOutsideCleanupRadius(Comp, GenSources))
            continue;  // Layer 2 过滤掉
        
        CandidateComponents.Add(Comp);
    }
    
    // Layer 3：计算优先级
    TArray<TPair<UPCGComponent*, double>> PriorityList;
    for (UPCGComponent* Comp : CandidateComponents)
    {
        double Priority = Comp→SchedulingPolicy→CalculatePriority(
            GenSources,
            Comp→GetBounds()
        );
        PriorityList.Add({Comp, Priority});
    }
    
    // 排序：高优先级的先
    PriorityList.Sort([](const auto& A, const auto& B)
    {
        return A.Value > B.Value;
    });
    
    // Layer 4：逐个分配任务
    for (const auto& [Comp, Priority] : PriorityList)
    {
        if (GetNumConcurrentGenerations() >= MaxConcurrent)
        {
            break;  // 达到并发上限，等待
        }
        
        Comp→GenerateInternal(
            /*bForce=*/false,
            /*Trigger=*/GenerateAtRuntime
        );
    }
}
```

---

#### 优先级函数深入

```cpp
double CalculatePriority(const IPCGGenSourceBase* GenSource, const FBox& Bounds)
{
    // 提取关键参数
    FVector SourcePos = GenSource→GetPosition();
    FVector SourceDir = GenSource→GetDirection();  // 通常是摄像头前向
    FVector BoundsCenter = Bounds.GetCenter();
    
    // 距离计算
    double Distance = FVector::Dist(SourcePos, BoundsCenter);
    // 约束在生成半径内
    double MaxGenerationDist = GenerationRadiusScaleFactor * BaseGridSize;
    if (Distance > MaxGenerationDist)
        return -1.0f;  // 超出范围，不生成
    
    // 距离权重：接近度反转
    // Distance=0 → DistancePriority=1.0（最高）
    // Distance=MaxDist → DistancePriority≈0（最低）
    double DistancePriority = 1.0 / (1.0 + Distance);
    
    // 方向权重（如果启用）
    double DirectionPriority = 0.0;
    if (bUseDirection)
    {
        // 计算从摄像头指向边界的向量
        FVector TowardsBounds = (BoundsCenter - SourcePos).Normalized();
        // 点积：
        // 若 TowardsBounds 与 SourceDir 平行 → DotProduct = 1.0
        // 若 TowardsBounds 与 SourceDir 垂直 → DotProduct = 0.0
        // 若 TowardsBounds 与 SourceDir 相反 → DotProduct = -1.0
        double DotProduct = FVector::DotProduct(SourceDir, TowardsBounds);
        // 约束到 [0, 1]
        DotProduct = FMath::Max(0.0, DotProduct);
        // 增强效果：使用二次方
        DirectionPriority = FMath::Pow(DotProduct, 2.0);
    }
    
    // 加权平均
    double FinalPriority = 
        (1.0 - DirectionWeight) * DistancePriority +
        DirectionWeight * DirectionPriority;
    
    return FinalPriority;
}
```

**可视化优先级计算**：
```
场景：玩家在位置 P，看向北方，一个 PCG 组件在 C 位置

P ←−−−−−−−−−− N−−−−−−−−−−→
    ↑
    │ 玩家前向
    │
C1 (北方，距离 100m)  → DistancePriority ≈ 0.9, DirectionPriority = 1.0
                        FinalPriority = 0.75 × 0.9 + 0.25 × 1.0 ≈ 0.925 ✓✓✓ 最优先

C2 (东方，距离 50m)   → DistancePriority ≈ 0.95, DirectionPriority ≈ 0.0
                        FinalPriority = 0.75 × 0.95 + 0.25 × 0.0 ≈ 0.710

C3 (南方，距离 200m)  → DistancePriority ≈ 0.8, DirectionPriority ≈ 0.0
                        FinalPriority = 0.75 × 0.8 + 0.25 × 0.0 ≈ 0.600

排序结果：C1 > C2 > C3
```

这样玩家立即看到前方的内容，侧面和背面的内容需要等待。

---

### Runtime 缓存与执行隔离

#### 为什么 Runtime 不能用全局缓存？

考虑一个场景：
```
时刻 0：
  玩家在位置 A
  PCG 组件 X（A 位置）生成
    ├─ 输入数据：周围景观
    ├─ 节点执行
    └─ 结果：生成 100 棵树

时刻 1：
  玩家移动到位置 B
  PCG 组件 Y（B 位置）生成
    ├─ 输入数据：完全不同的景观
    ├─ 节点查询"全局缓存"
    ├─ 意外命中：找到了组件 X 的缓存结果...
    └─ 结果：在错误的位置生成了 100 棵树 ❌ Bug!
```

问题出在哪？
- 缓存键只包含 `(NodeId, InputDataCrc, SettingsCrc)`
- 没有包含 `(ComponentId, Position)` 这样的位置信息
- 结果：不同位置的组件生成结果被错误地混淆

#### Runtime 的解决方案

```cpp
class FPCGGraphPerExecutionCache
{
    // 每个生成任务都有独立的缓存
    TMap<FPCGTaskId, FExecutionCacheData> ExecutionCache;
    
    // 任务 ID 是唯一的，不会重复
    // Task 1: 组件 X 生成 → Cache[Task1]
    // Task 2: 组件 Y 生成 → Cache[Task2]
    // Task 3: 组件 Z 生成 → Cache[Task3]
    // 三个完全独立的缓存空间！
};
```

**生命周期**：
```
创建任务 Task1
    ↓
执行 Graph
    ├─ 节点 A 执行 → Cache[Task1][NodeA] = 结果 A
    ├─ 节点 B 执行 → Cache[Task1][NodeB] = 结果 B
    └─ 节点 C 查询 → Cache[Task1] 中寻找...
        ├─ 命中 A 的结果？不！
        │   因为 C 的输入来自 B
        │   而 B 的输入来自 A
        │   完全的有向无环图执行
        └─ 最终输出
    ↓
Task1 完成
    ↓
清空 Cache[Task1]
    ├─ 释放内存 ✓
    └─ 逻辑孤立 ✓（不会污染其他任务）

创建任务 Task2（完全新的缓存）
    ↓
...
```

**关键优势**：
1. **内存安全**：每个任务结束后立即清理
2. **逻辑隔离**：不同任务的缓存完全独立
3. **并发友好**：多个任务可安全并行执行
4. **CRC 不需要**：因为执行本身是确定的，不需要校验

---

## 第三部分：对比总结

### 执行环节对比矩阵

| 环节 | Editor-time | Runtime | 原因 |
|------|-------------|---------|------|
| **触发条件** | 用户按钮 | Scheduler 内部决策 | Editor = 手动控制，Runtime = 自动化 |
| **执行时机** | 同步阻塞 | 异步、分散于多帧 | Editor = 即时反馈，Runtime = 避免卡顿 |
| **并发数** | 单个（阻塞等待） | 受限（通常 ≤16） | Editor = 响应式单线程，Runtime = 受限并发 |
| **缓存作用域** | 全局、跨执行 | 执行期限、任务隔离 | Editor = 加速迭代，Runtime = 防止污染 |
| **数据持久化** | Normal=保存，Preview=不保存 | 强制临时、不保存 | Editor = 灵活，Runtime = 必须临时 |
| **优先级** | N/A | 距离、方向加权 | Editor = N/A，Runtime = 优化用户体验 |
| **资源清理** | 手动 Cleanup() | 自动距离驱动 | Editor = 控制权在设计师，Runtime = 自动化 |

### 为什么这种设计？

```
设计目标：
  Editor ─────→ 给设计师快速反馈和灵活控制
  Runtime ────→ 给玩家流畅体验和自动化管理

约束条件：
  内存：editor 充足，runtime 严格
  CPU：editor 可接受延迟，runtime 必须实时
  磁盘：editor 期望持久化，runtime 必须临时

结果：
  虽然使用相同的图形语言（IPCGElement）
  但两套完全不同的执行系统（调度、缓存、管理）
  这是一个"技术与业务需求的完美妥协"
```

---

## Q&A

### Q1: 为什么两套系统不能统一？

**A**: 因为优化目标互相矛盾：
- **缓存全局化**对 Editor 有利（加速），对 Runtime 有害（内存溢出）
- **异步分散**对 Runtime 有利（不卡顿），对 Editor 有害（反馈延迟）
- **保存资源**对 Editor 有利（一致性），对 Runtime 有害（文件膨胀）

统一系统会让两边都不满意。

### Q2: 如果用户把 Runtime 组件改成 Normal 模式会怎样？

**A**: 系统有防守：
1. UI 上禁用（灰色不可选）
2. 运行时代码检查：
```cpp
if (IsManagedByRuntimeGenSystem())
{
    ensure(CurrentEditingMode == Preview);
    // 如果不是 Preview，强制改成 Preview
    CurrentEditingMode = Preview;
}
```

### Q3: 启用缓存调试有什么作用？

**A**: CVars 允许你观察缓存行为：
```cpp
pcg.Cache.EditorCleanupLevel = 2  // 定期清理缓存，测试缓存效率
pcg.Cache.CleanupLevel = 0        // Runtime 缓存管理（通常无关）
```

关闭缓存（改成不同的冲吧策略）后生成变慢，说明缓存确实在加速。

### Q4: RuntimeGenScheduler 的 Tick 怎么和游戏 Tick 同步？

**A**: 通过 FTickableGameObject：
```cpp
class UPCGRuntimeGenScheduler : public FTickableGameObject
{
    virtual void Tick(float DeltaTime) 
    {
        // 每帧调用一次，集成到游戏主循环
        TickScheduling(DeltaTime);
        TickCleanup(DeltaTime);
    }
};
```

它是游戏 Tick 的一个标准成员，自动调用。

