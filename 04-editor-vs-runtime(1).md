# PCG 系统：Editor-time PCG 与 Runtime PCG 详细对比分析



---

## 前言：为什么要分离两套执行系统？

在深入细节之前，需要理解一个核心设计问题：**为什么 UE 要为相同的图形语言设计两套完全不同的执行系统而不是统一？**

### 核心约束

PCG 系统面临两个**互相矛盾的需求**：

1. **Editor-time 需求**
   - ✅ 需要**即时反馈**：用户修改图形参数后立即看到结果
   - ✅ 需要**跨执行复用**：多次生成时复用计算结果（加快编辑迭代）
   - ✅ 需要**持久化存储**：生成结果保存到关卡文件
   - ⚠️ 内存使用较少关键（编辑器只需处理设计者视角）

2. **Runtime 需求**
   - ✅ 需要**动态响应**：根据玩家距离/视角实时生成
   - ✅ 需要**及时清理**：内存严格约束，必须立即释放不需要的资源
   - ✅ 需要**避免磁盘膨胀**：生成资源不能保存到关卡
   - ⚠️ **性能是第一优先级**

### 设计决策

因此 UE 采取了**"一个图形语言，两套执行引擎"**的方案：

```
相同的图形定义（IPCGElement、UPCGGraph）
        ↓
    ┌───┴───┐
    ↓       ↓
Editor系统  Runtime系统
(FPCGGraphCache) (FPCGGraphPerExecutionCache)
(即时反馈+复用)  (动态+及时清理)
```

---

## 一、核心结论对比

| 特征 | 说明 |
|------|------|
| **图形语言** | ✅ 完全相同（`IPCGElement`、`UPCGGraph`、数据流机制） |
| **执行引擎** | ❌ 完全不同（触发方式、调度策略、资源生命周期） |
| **调度方式** | **Editor**：同步立即执行；**Runtime**：异步优先级调度 |
| **数据持久化** | **Editor**：保存到关卡；**Runtime** ：临时不保存 |
| **缓存策略** | **Editor**：跨执行全局缓存；**Runtime**：执行期临时缓存 |

---

## 二、执行流程追踪：从用户操作到资源生成

### 2.1 Editor-time 执行流程（同步阻塞式）

#### 流程概览
```
GenerateLocal(bForce=true)
        ↓
GenerateInternal() 
        ↓
检查门槛条件
        ↓
调用 GetSubsystem()->ScheduleComponent()
        ↓
执行 Graph 中的所有节点
        ↓
查询 FPCGGraphCache 获取缓存结果
        ↓
[没有缓存] → 执行节点逻辑 → 生成输出数据 → 存入缓存
        ↓
PostProcessGraph() 处理生成结果
        ↓
标记 bGenerated=true
        ↓
保存结果到 GeneratedResources
        ↓
根据编辑模式决定是否 Modify() 关卡文件
        ↓
完成，用户看到生成的内容
```

#### 代码逻辑追踪（`PCGComponent.cpp`）

**第一步：调用入口**（Line 611）
```cpp
FPCGTaskId UPCGComponent::GenerateInternal(
    bool bForce,
    EPCGHiGenGrid Grid,
    EPCGComponentGenerationTrigger RequestedGenerationTrigger,
    const TArray<FPCGTaskId>& Dependencies
)
{
    // 门槛检查 1：是否已在生成中？
    if (IsGenerating() || !GetSubsystem() || !ShouldGenerate(bForce, RequestedGenerationTrigger))
    {
        return InvalidPCGTaskId;  // 防止重入，避免并发生成
    }

    // 门槛检查 2：是否应该标记关卡为脏状态？
    Modify(!IsInPreviewMode());  // 关键：Preview 模式不修改关卷
    
    // 清空上次执行的输出
    bProceduralInstancesInUse = false;
    
    // 调度任务给 Subsystem
    CurrentGenerationTask = GetSubsystem()->ScheduleComponent(this, Grid, bForce, Dependencies);
    
    if (CurrentGenerationTask != InvalidPCGTaskId)
    {
        ClearPerPinGeneratedOutput();
        // 广播开始信号
        OnPCGGraphStartGeneratingDelegate.Broadcast(this);
    }
    
    return CurrentGenerationTask;
}
```

**关键设计说明**：
- `Modify(!IsInPreviewMode())` 是**数据持久化的控制点**
  - 如果 `CurrentEditingMode == Normal`，则 `Modify()` 被调用 → 关卷被标记为脏状态 → 用户保存时生成资源被保存
  - 如果 `CurrentEditingMode == Preview`，则 `Modify()` �xc不被调用 → 关卷保持干净 → 生成资源只存在于运行时内存

**第二步：Graph 执行**
获取已缓存的结果或执行节点：
```cpp
// 来自 PCGGraphExecutor
EPCGCachingStatus RetrieveResultsFromCache(
    IPCGGraphCache* Cache,  // FPCGGraphCache 实例
    const UPCGNode* Node,
    const FPCGDataCollection& Input,
    IPCGGraphExecutionSource* ExecutionSource,
    FPCGDataCollection& Output
)
```

**缓存工作机制**（重要！）：
1. 计算节点的输入数据CRC（Cyclic Redundancy Check）
2. 在 `FPCGGraphCache` 中查找：`(NodeId, InputCRC) → OutputData`
3. **命中**：直接返回缓存数据，节点跳过执行
4. **未命中**：执行节点逻辑，生成新数据，存入缓存

**为什么 Editor 需要这个缓存？**
假设有一个复杂的 PCG 图形，用户只修改了图形末尾的参数：
- **无缓存**：所有节点从头执行，用户等待时间长 ❌
- **有缓存**：前面的节点复用缓存结果，只执行后面改动影响的节点 ✅

**第三步：后处理**（Line 690）
```cpp
void UPCGComponent::PostProcessGraph(
    const FBox& InNewBounds,
    bool bInGenerated,
    FPCGContext* Context
)
{
    LastGeneratedBounds = InNewBounds;
    
    // 关键：标记生成完成
    bGenerated = true;
    
    // 清理未使用的资源
    CleanupUnusedManagedResources();
    
    // 处理生成的数据
    if (GeneratedGraphOutput.TaggedData.Num() > 0)
    {
        // 优化 1：数据平坦化（如果可以"窃取"）
        bool bDataCanBeStolen = !TaggedData.bIsUsedMultipleTimes;
        if (bDataCanBeStolen && CVarDisableStealingForFlattenInPostProcessGraph)
        {
            // 将点数组数据转为平坦结构，减少内存碎片
            Flatten();
        }
        
        // 优化 2：数据格式转换（如果需要）
        if (CVarConvertToPointDataInPostProcessGraph)
        {
            ConvertPointArrayDataToPointData();
        }
    }
}
```

**设计意图**：
- `bGenerated = true` 是**状态机**的重要标志，表示当前有可用的生成结果
- `CleanupUnusedManagedResources()` 清理前次生成中未被新实例重用的资源
- 数据优化是**内存管理**的体现

---

### 2.2 Runtime 执行流程（异步优先级调度式）

#### 流程概览
```
PCGRuntimeGenScheduler::Tick() 每帧执行
        ↓
遍历世界中所有 GenerateAtRuntime 组件
        ↓
对于每个组件，执行优先级评估
        ↓
[优先级评估]
  ├─ 获取所有活跃生成源（玩家摄像头等）
  ├─ 调用 SchedulingPolicy→CalculatePriority()
  ├─ 计算：距离、方向、视锥体裁剪
  └─ 结果：优先级值（高值=优先生成）
        ↓
按优先级排序，逐个调度生成任务
        ↓
任务队列管理：最多同时 N 个生成任务
        ↓
执行 Graph（异步线程）
        ↓
使用 FPCGGraphPerExecutionCache（不跨执行）
        ↓
生成资源标记为临时（bMarkedTransientOnLoad=true）
        ↓
执行完成后立即清空缓存
        ↓
TickCleanup() 检查 Cull 条件
        ↓
[距离过远？] → ShouldCull() → 清理该区域生成资源
        ↓
继续下一帧循环
```

#### 代码逻辑追踪（`PCGRuntimeGenScheduler.cpp`）

**第一步：调度循环**
```cpp
void UPCGRuntimeGenScheduler::Tick(
    double InDeltaTime,
    const TSet<IPCGGenSourceBase*>& GenSources,
    const APCGWorldActor* InPCGWorldActor,
    double InEndTime
)
{
    // 关键：获取所有 Runtime 组件
    TSet<IPCGGenSourceBase*> ActiveGenSources = GenSources;
    
    // 循环每个生成源（如玩家摄像头）
    for (IPCGGenSourceBase* GenSource : ActiveGenSources)
    {
        // 局部组件还是分区组件？
        if (IsLocalGenSource(GenSource))
        {
            // 本地组件：检查世界流是否就位
            if (!IsWorldPartitionCellLoaded(GenSource->GetPosition()))
            {
                continue;  // 跳过这个生成源
            }
        }
        
        // 获取该生成源周围的所有组件
        TArray<UPCGComponent*> ComponentsToConsider = 
            GetComponentsInGenerationRadius(GenSource);
        
        // 对每个组件评估优先级
        TArray<PriorityQueueEntry> PriorityQueue;
        for (UPCGComponent* Component : ComponentsToConsider)
        {
            // 调用组件的调度策略
            if (Component->SchedulingPolicy→ShouldGenerate(
                GenSource,
                Component→GetBounds(),
                Component→Use2DGrid()))
            {
                double Priority = Component→SchedulingPolicy→CalculatePriority(
                    GenSource,
                    Component→GetBounds(),
                    Component→Use2DGrid()
                );
                
                PriorityQueue.Add({Component, Priority});
            }
        }
        
        // 按优先级排序
        PriorityQueue.Sort([](const auto& A, const auto& B)
        {
            return A.Priority > B.Priority;  // 降序
        });
        
        // 逐个生成，遵守并发限制
        for (const PriorityQueueEntry& Entry : PriorityQueue)
        {
            if (GetNumConcurrentGenerations() >= CVarNumGeneratingComponentsAtSameTime)
            {
                break;  // 达到并发上限，等待某个任务完成
            }
            
            // !关键：异步调度，不阻塞主线程
            Entry.Component→GenerateInternal(
                /*bForce=*/false,
                /*Grid=*/EPCGHiGenGrid::Uninitialized,
                /*Trigger=*/EPCGComponentGenerationTrigger::GenerateAtRuntime
            );
        }
    }
}
```

**第二步：优先级计算**（`PCGSchedulingPolicyDistanceAndDirection.cpp`）
```cpp
double UPCGSchedulingPolicyDistanceAndDirection::CalculatePriority(
    const IPCGGenSourceBase* InGenSource,
    const FBox& GenerationBounds,
    bool bUse2DGrid
) const
{
    // 获取生成源位置
    FVector SourcePosition = InGenSource→GetPosition();
    FVector SourceDirection = InGenSource→GetDirection();
    
    // 计算到生成边界的距离
    double Distance = FMath::Max(0.0, 
        CalculateMinDistanceToBounds(SourcePosition, GenerationBounds));
    
    // 距离权重：越近优先级越高
    double DistancePriority = 1.0 / (1.0 + Distance);
    
    // 方向权重（如果启用）
    double DirectionPriority = 0.0;
    if (bUseDirection)
    {
        // 计算方向偏差
        FVector ToBounds = (GenerationBounds.GetCenter() - SourcePosition).Normalized();
        double DotProduct = FMath::Max(0.0, FVector::DotProduct(SourceDirection, ToBounds));
        DirectionPriority = FMath::Pow(DotProduct, 2.0);  // 二次方增强效果
    }
    
    // 组合得到最终优先级
    double FinalPriority = 
        (1.0 - DirectionWeight) * DistancePriority + 
        DirectionWeight * DirectionPriority;
    
    return FinalPriority;
}
```

**设计意图**：
- **距离权重**：表示"靠近生成源的内容应该优先生成"
- **方向权重**：表示"在生成源前方的内容应该优先生成（如玩家前方）"
- 这两个权重加权平均，使得 Runtime 系统能够智能调度

**第三步：清理循环**
```cpp
void UPCGRuntimeGenScheduler::TickCleanup(
    const TSet<IPCGGenSourceBase*>& GenSources,
    const APCGWorldActor* InPCGWorldActor,
    double InEndTime
)
{
    // 查找已生成但距离生成源过远的组件
    TArray<UPCGComponent*> ComponentsToClean;
    for (UPCGComponent* Component : AllRuntimeComponents)
    {
        // 检查是否所有生成源都超出清理半径
        bool bShouldCull = true;
        for (IPCGGenSourceBase* GenSource : GenSources)
        {
            double CleanupRadius = Component→GetCleanupRadius();
            if (DistanceToBounds(GenSource, Component) < CleanupRadius)
            {
                bShouldCull = false;
                break;
            }
        }
        
        if (bShouldCull && Component→SchedulingPolicy→ShouldCull())
        {
            ComponentsToClean.Add(Component);
        }
    }
    
    // 清理这些组件的生成资源
    for (UPCGComponent* Component : ComponentsToClean)
    {
        Component→CleanupLocal();  // 异步清理，释放内存
    }
}
```

**核心差异总结**

| 阶段 | Editor-time | Runtime |
|------|-------------|---------|
| **何时调用** | 用户按钮/Blueprint | PCGRuntimeGenScheduler::Tick()（每帧） |
| **执行方式** | 同步阻塞 | 异步非阻塞 |
| **优先级决策** | 无（立即执行） | 复杂的距离/方向计算 |
| **并发管理** | 无限制（单组件） | 最多 N 个并发任务 |
| **缓存策略** | 全局跨执行 | 执行期临时 |
| **资源生命周期** | 手动 Cleanup() | 自动距离驱动 Cleanup() |

## 三、生成触发方式（决定何时执行）

### 3.1 触发枚举定义

### 2.1 枚举定义（`EPCGComponentGenerationTrigger`）

**文件位置**：`Engine/Plugins/PCG/Source/PCG/Public/PCGComponent.h` (Line 71-77)

```cpp
UENUM(Blueprintable)
enum class EPCGComponentGenerationTrigger : uint8
{
    GenerateOnLoad    UMETA(ToolTip = "Generates only when the component is loaded into the level."),
    GenerateOnDemand  UMETA(ToolTip = "Generates only when requested (e.g. via Blueprint)."),
    GenerateAtRuntime UMETA(ToolTip = "Generates only when scheduled by the Runtime Generation Scheduler.")
};
```

### 2.2 Editor-time 生成流程

#### 特点
- **立即同步执行**
- **编辑器 UI 触发** 或 **Blueprint 手动调用**
- **阻塞式**（等待生成完成）

#### 代码实现

**文件位置**：`Engine/Plugins/PCG/Source/PCG/Public/PCGComponent.h` (Line 254-258)

```cpp
class UPCGComponent : public UActorComponent
{
    // 立即生成，处理 GenerateOnLoad 和 GenerateOnDemand
    UE_API void GenerateLocal(
        EPCGComponentGenerationTrigger RequestedGenerationTrigger,
        bool bForce,
        EPCGHiGenGrid Grid = EPCGHiGenGrid::Uninitialized,
        const TArray<FPCGTaskId>& Dependencies = {}
    );

    UE_API FPCGTaskId GenerateLocalGetTaskId(
        EPCGComponentGenerationTrigger RequestedGenerationTrigger,
        bool bForce,
        EPCGHiGenGrid Grid = EPCGHiGenGrid::Uninitialized
    );
};
```

#### 触发条件

**文件位置**：`Engine/Plugins/PCG/Source/PCG/Public/PCGComponent.h` (Line 349-364)

```cpp
UPROPERTY(BlueprintReadWrite, EditAnywhere, Category = "Settings|Generation", 
          meta = (DisplayPriority = 200))
EPCGComponentGenerationTrigger GenerationTrigger = EPCGComponentGenerationTrigger::GenerateOnLoad;

// 仅当 GenerateOnDemand 时可用
UPROPERTY(BlueprintReadOnly, EditAnywhere, Category = "Settings|Advanced", 
          meta = (EditCondition = "GenerationTrigger == EPCGComponentGenerationTrigger::GenerateOnDemand"))
bool bGenerateInEditor = true;
```

### 2.3 Runtime 生成流程

#### 特点
- **异步调度** 
- **根据距离/方向优先级动态生成**
- **由 `PCGRuntimeGenScheduler` 管理**
- **非阻塞式**

#### 关键类与方法

**文件位置**：`Engine/Plugins/PCG/Source/PCG/Public/RuntimeGen/PCGRuntimeGenScheduler.h`

```cpp
class UPCGRuntimeGenScheduler
{
    // 识别 Runtime 组件
    bool IsManagedByRuntimeGenSystem() const 
    { 
        return GenerationTrigger == EPCGComponentGenerationTrigger::GenerateAtRuntime; 
    }

    // 核心调度方法
    void Tick(
        double InDeltaTime,
        const TSet<IPCGGenSourceBase*>& GenSources,
        const APCGWorldActor* InPCGWorldActor,
        double InEndTime
    );

    // 清理生成的资源
    void TickCleanup(
        const TSet<IPCGGenSourceBase*>& GenSources,
        const APCGWorldActor* InPCGWorldActor,
        double InEndTime
    );
};
```

#### 生成源接口

**文件位置**：`Engine/Plugins/PCG/Source/PCG/Public/RuntimeGen/GenSources/PCGGenSourceBase.h`

```cpp
UINTERFACE(MinimalAPI, BlueprintType)
class UPCGGenSourceBase : public UInterface
{
    GENERATED_BODY()
};

/**
 * PCG 生成源代表世界中的一个对象，触发附近的 PCG 组件通过
 * Runtime Generation Scheduler 进行生成。
 */
class IPCGGenSourceBase
{
    GENERATED_BODY()

public:
    // 每 Tick 更新生成源的缓存数据（例如视锥体）
    virtual void Tick() {}

    // 获取生成源的世界空间位置
    virtual TOptional<FVector> GetPosition() const PURE_VIRTUAL(
        UPCGGenSourceBase::GetPosition, 
        return TOptional<FVector>();
    );

    // 获取生成源的前向矢量
    virtual TOptional<FVector> GetDirection() const PURE_VIRTUAL(
        UPCGGenSourceBase::GetDirection, 
        return TOptional<FVector>();
    );

    // 获取视锥体（用于距离和方向计算）
    virtual TOptional<FConvexVolume> GetViewFrustum(bool bIs2DGrid) const 
    { 
        return TOptional<FConvexVolume>(); 
    }

    // 是否为本地生成源（客户端-服务器相关）
    virtual bool IsLocal() const { return true; }
};
```

---

## 三、调度策略

### 3.1 基础调度策略接口

**文件位置**：`Engine/Plugins/PCG/Source/PCG/Public/RuntimeGen/SchedulingPolicies/PCGSchedulingPolicyBase.h`

```cpp
UCLASS(MinimalAPI, Abstract, BlueprintType)
class UPCGSchedulingPolicyBase : public UObject
{
    GENERATED_BODY()

public:
    /**
     * 计算生成源的优先级
     * @param InGenSource 生成源
     * @param GenerationBounds 生成边界
     * @param bUse2DGrid 是否使用 2D 网格
     * @return 优先级值（越高越优先）
     */
    virtual double CalculatePriority(
        const IPCGGenSourceBase* InGenSource,
        const FBox& GenerationBounds,
        bool bUse2DGrid
    ) const { return 0.0; }

    /**
     * 决定是否应该生成
     */
    virtual bool ShouldGenerate(
        const IPCGGenSourceBase* InGenSource,
        const FBox& GenerationBounds,
        bool bUse2DGrid
    ) const { return true; }

    /**
     * 决定是否应该清理（移除已生成内容）
     */
    virtual bool ShouldCull(
        const IPCGGenSourceBase* InGenSource,
        const FBox& GenerationBounds,
        bool bUse2DGrid
    ) const { return false; }
};
```

### 3.2 距离与方向优先级策略

**文件位置**：`Engine/Plugins/PCG/Source/PCG/Public/RuntimeGen/SchedulingPolicies/PCGSchedulingPolicyDistanceAndDirection.h`

```cpp
UCLASS(MinimalAPI, BlueprintType)
class UPCGSchedulingPolicyDistanceAndDirection : public UPCGSchedulingPolicyBase
{
    GENERATED_BODY()

public:
    // 根据到生成源的距离计算优先级
    virtual double CalculatePriority(
        const IPCGGenSourceBase* InGenSource,
        const FBox& GenerationBounds,
        bool bUse2DGrid
    ) const override;

    // 基于距离判断是否应该生成
    virtual bool ShouldGenerate(
        const IPCGGenSourceBase* InGenSource,
        const FBox& GenerationBounds,
        bool bUse2DGrid
    ) const override;

    // 基于距离判断是否应该清理
    virtual bool ShouldCull(
        const IPCGGenSourceBase* InGenSource,
        const FBox& GenerationBounds,
        bool bUse2DGrid
    ) const override;

public:
    // 生成半径（根据网格大小配置）
    UPROPERTY(BlueprintReadWrite, EditAnywhere, 
              Category = "RuntimeGeneration|Scheduling Policy Parameters")
    double GenerationRadiusScaleFactor = 1.0;

    // 清理半径
    UPROPERTY(BlueprintReadWrite, EditAnywhere,
              Category = "RuntimeGeneration|Scheduling Policy Parameters")
    double CleanupRadiusScaleFactor = 0.5;

    // 使用方向权重
    UPROPERTY(BlueprintReadWrite, EditAnywhere,
              Category = "RuntimeGeneration|Scheduling Policy Parameters")
    double DirectionWeight = 0.0;

    // 视锥体裁剪参数
    UPROPERTY(BlueprintReadWrite, EditAnywhere,
              Category = "RuntimeGeneration|Scheduling Policy Parameters",
              meta = (EditCondition = "bUseFrustumCulling"))
    double CullFrustumThreshold = 1.5;
};
```

---

## 四、数据持久化

### 4.1 Editor-time 资源保存

**文件位置**：`Engine/Plugins/PCG/Source/PCG/Public/PCGComponent.h` (Line 775-778)

```cpp
class UPCGComponent : public UActorComponent
{
    // 生成的资源（Actor、Component）被保存到 .umap 文件中
    TArray<TObjectPtr<UPCGManagedResource>> GeneratedResources;

    // 预览模式时加载的资源
    TArray<TObjectPtr<UPCGManagedResource>> LoadedPreviewResources;

    // 保存生成的图形输出数据
    FPCGDataCollection GeneratedGraphOutput;

    // 加载预览模式的数据
    FPCGDataCollection LoadedPreviewGeneratedGraphOutput;
};
```

#### 资源管理代码

**文件位置**：`Engine/Plugins/PCG/Source/PCG/Public/PCGManagedResource.h` (Line 15-100)

```cpp
UCLASS(MinimalAPI, BlueprintType)
class UPCGManagedResource : public UObject
{
    GENERATED_BODY()

public:
    /**
     * 根据 bHardRelease 标志释放或标记为未使用
     * @param bHardRelease true = 硬释放（完全删除）
     *                     false = 软释放（标记为未使用，可重用）
     */
    UE_API virtual bool Release(
        bool bHardRelease,
        TSet<TSoftObjectPtr<AActor>>& OutActorsToDelete
    );

    // 如果未使用则释放资源
    UE_API virtual bool ReleaseIfUnused(
        TSet<TSoftObjectPtr<AActor>>& OutActorsToDelete
    );

    // 资源是否可被使用
    UE_API virtual bool CanBeUsed() const;

    // 是否应在卸载时释放（仅 Runtime 为 true）
    virtual bool ReleaseOnTeardown() const { return false; }

    // 标记资源为已使用
    virtual void MarkAsUsed() { bIsMarkedUnused = false; }

    // 标记资源已重用
    virtual void MarkAsReused() { bIsMarkedUnused = false; }

protected:
    UPROPERTY(VisibleAnywhere, Category = GeneratedData)
    FPCGCrc Crc;

    UPROPERTY(Transient, VisibleAnywhere, Category = GeneratedData)
    bool bIsMarkedUnused = false;

#if WITH_EDITORONLY_DATA
    // Runtime 资源在加载时被标记为临时
    UPROPERTY(VisibleAnywhere, Category = GeneratedData)
    bool bMarkedTransientOnLoad = false;

    UPROPERTY(Transient)
    bool bIsPreview = false;
#endif
};
```

### 4.2 Runtime 资源生命周期

**文件位置**：`Engine/Plugins/PCG/Source/PCG/Public/PCGComponent.h` (Line 537-552)

```cpp
class UPCGComponent : public UActorComponent
{
    // 判断该组件是否由 Runtime 系统管理
    bool IsManagedByRuntimeGenSystem() const 
    { 
        return GenerationTrigger == EPCGComponentGenerationTrigger::GenerateAtRuntime; 
    }

    // 获取当前编辑模式（Runtime 总是 Preview）
    bool IsInPreviewMode() const 
    { 
        return CurrentEditingMode == EPCGEditorDirtyMode::Preview; 
    }

    // 当 Runtime 组件被卸载时，清理资源
    void OnComponentDestroyed(bool bDestroyingHierarchy);
};
```

**文件位置**：`Engine/Plugins/PCG/Source/PCG/Public/PCGComponent.h` (Line 640-641)

```cpp
/**
 * 当前编辑模式取决于序列化模式和加载状态。
 * 如果组件设置为 GenerateAtRuntime，这将表现为 Preview 模式。
 */
UPROPERTY(Transient, EditAnywhere, Category = "Editing Settings",
          meta = (DisplayName = "Editing Mode",
                  EditCondition = "!bIsComponentLocal && "
                                 "GenerationTrigger != EPCGComponentGenerationTrigger::GenerateAtRuntime",
                  DisplayPriority = 300))
EPCGEditorDirtyMode CurrentEditingMode;
```

---

## 五、缓存机制

### 5.1 Editor-time 全局缓存

**文件位置**：`Engine/Plugins/PCG/Source/PCG/Private/Graph/PCGGraphExecutor.h` (Line 145-148)

```cpp
class FPCGGraphExecutor
{
public:
    // 获取全局缓存（跨执行共享）
    FPCGGraphCache& GetCache() { return GraphCache; }

    // 获取缓存条目数量
    uint32 GetGraphCacheEntryCount(IPCGElement* InElement) const 
    { 
        return GraphCache.GetGraphCacheEntryCount(InElement); 
    }

    // 获取缓存调试状态
    bool IsGraphCacheDebuggingEnabled() const 
    { 
        return GraphCache.IsDebuggingEnabled(); 
    }

private:
    FPCGGraphCache GraphCache;  // 全局缓存实例
};
```

#### 缓存特点

- **跨执行持久**：多次生成时能从缓存中查询节点结果
- **优化编辑**：避免重复计算相同的节点
- **关键代码**（`Engine/Plugins/PCG/Source/PCG/Public/PCGElement.h` Line 172）：

```cpp
class IPCGElement
{
public:
    /**
     * 尝试从缓存中检索结果
     */
    UE_API EPCGCachingStatus RetrieveResultsFromCache(
        IPCGGraphCache* Cache,
        const UPCGNode* Node,
        const FPCGDataCollection& Input,
        IPCGGraphExecutionSource* ExecutionSource,
        FPCGDataCollection& Output,
        FPCGCrc* OutCrc = nullptr
    ) const;
};
```

### 5.2 Runtime 执行期缓存

**文件位置**：`Engine/Plugins/PCG/Source/PCG/Private/Graph/PCGGraphPerExecutionCache.h`

```cpp
class FPCGGraphPerExecutionCache
{
public:
    /**
     * 获取执行期间缓存的 PCG 数据
     */
    UPCGData* GetExecutionCachePCGData(
        FPCGTaskId InGraphExecutionTaskId,
        EPCGPerExecutionCacheDataType InExecutionCacheDataType,
        bool& bOutFound
    );

    /**
     * 设置执行期间缓存的 PCG 数据
     */
    void SetExecutionCachePCGData(
        FPCGTaskId InGraphExecutionTaskId,
        EPCGPerExecutionCacheDataType InExecutionCacheDataType,
        UPCGData* InData
    );

    // 边界缓存
    TOptional<FBox> GetExecutionCacheBounds(
        FPCGTaskId InGraphExecutionTaskId,
        EPCGPerExecutionCacheDataType InExecutionCacheDataType
    );

    void SetExecutionCacheBounds(
        FPCGTaskId InGraphExecutionTaskId,
        EPCGPerExecutionCacheDataType InExecutionCacheDataType,
        const FBox& InBounds
    );

private:
    // 执行期间缓存，执行完成后清空
    TMap<FPCGTaskId, FExecutionCacheData> ExecutionCache;
};
```

#### 缓存特点

- **执行期间临时**：在单次生成执行期间存储中间数据
- **自动清理**：执行完成后释放所有内存
- **避免内存泄漏**：不跨执行边界存储

**文件位置**：`Engine/Plugins/PCG/Source/PCG/Private/Graph/PCGGraphExecutor.h` (Line 167-188)

```cpp
class FPCGGraphExecutor
{
public:
    // 获取执行期间缓存的数据
    UPCGData* GetPCGData(FPCGTaskId InGraphExecutionTaskId, bool& bOutFound) 
    { 
        return PerExecutionCache.GetExecutionCachePCGData(
            InGraphExecutionTaskId,
            EPCGPerExecutionCacheDataType::PCGData,
            bOutFound
        ); 
    }

    UPCGData* GetActorPCGData(FPCGTaskId InGraphExecutionTaskId, bool& bOutFound) 
    { 
        return PerExecutionCache.GetExecutionCachePCGData(
            InGraphExecutionTaskId,
            EPCGPerExecutionCacheDataType::ActorData,
            bOutFound
        ); 
    }

    UPCGData* GetLandscapePCGData(FPCGTaskId InGraphExecutionTaskId, bool& bOutFound) 
    { 
        return PerExecutionCache.GetExecutionCachePCGData(
            InGraphExecutionTaskId,
            EPCGPerExecutionCacheDataType::LandscapeData,
            bOutFound
        ); 
    }

private:
    FPCGGraphPerExecutionCache PerExecutionCache;  // 执行期缓存
};
```

---

## 六、编辑模式安全机制

### 6.1 编辑模式定义

**文件位置**：`Engine/Plugins/PCG/Source/PCG/Public/PCGCommon.h` (Line 434-435)

```cpp
UENUM(Blueprintable)
enum class EPCGEditorDirtyMode : uint8
{
    /**
     * Normal 模式：生成变更会标记组件为脏状态并保存到关卡文件
     * - 生成资源被锁定在关卡中
     * - 下次加载时恢复相同的生成结果
     */
    Normal UMETA(Tooltip = ""),

    /**
     * Preview 模式：生成变更不会标记组件脏状态，也不会保存任何生成资源
     * - 生成的资源仅用于预览
     * - 关闭编辑器时丢失所有生成结果
     * 也表示加载后保留的最后一次保存的生成（直到触发新生成）
     */
    Preview UMETA(Tooltip = ""),

    /**
     * LoadAsPreview 模式：表现为 Normal 直到下次加载
     * 加载后表现为 Preview 模式，进一步生成变更不会脏状态
     */
    LoadAsPreview UMETA(Tooltip = "")
};
```

### 6.2 Runtime 强制 Preview 模式

**约束代码**：`Engine/Plugins/PCG/Source/PCG/Public/PCGComponent.h` (Line 641)

```cpp
// Runtime 组件的编辑模式被隐藏且强制为 Preview
UPROPERTY(Transient, EditAnywhere, Category = "Editing Settings",
          meta = (DisplayName = "Editing Mode",
                  // 当组件为 Runtime 时，此字段不可编辑
                  EditCondition = "!bIsComponentLocal && "
                                 "GenerationTrigger != EPCGComponentGenerationTrigger::GenerateAtRuntime",
                  DisplayPriority = 300))
EPCGEditorDirtyMode CurrentEditingMode;
```

**作用**：
- ✅ 防止 Runtime 生成的资源被意外保存到关卡
- ✅ 确保运行时生成的内容不污染关卡数据
- ✅ 支持动态清理和重新生成

---

## 七、动态跟踪机制（仅 Editor-time）

**文件位置**：`Engine/Plugins/PCG/Source/PCG/Public/PCGComponent.h` (Line 138-142)

```cpp
class UPCGComponent : public UActorComponent
{
    /**
     * 注册动态跟踪
     * 当被跟踪的元素改变时，触发自动重新生成
     */
    UE_API virtual void RegisterDynamicTracking(
        const UPCGSettings* InSettings,
        const TArrayView<TPair<FPCGSelectionKey, bool>>& InDynamicKeysAndCulling
    ) override;

    UE_API virtual void RegisterDynamicTracking(
        const FPCGSelectionKeyToSettingsMap& InKeysToSettings
    ) override;

    // 获取动态跟踪优先级
    virtual FPCGDynamicTrackingPriority GetDynamicTrackingPriority() const override;

private:
    // 当前执行的动态跟踪信息
    FPCGSelectionKeyToSettingsMap CurrentExecutionDynamicTracking;
    TSet<const UPCGSettings*> CurrentExecutionDynamicTrackingSettings;
    mutable FTransactionallySafeCriticalSection CurrentExecutionDynamicTrackingLock;
};
```

**特点**：
- 仅在编辑器中使用
- 当跟踪的对象改变时自动刷新生成
- Runtime 不支持此机制

---

## 八、运行时生成参数

**文件位置**：`Engine/Plugins/PCG/Source/PCG/Public/PCGComponent.h` (Line 356-367)

```cpp
class UPCGComponent : public UActorComponent
{
    // Runtime 生成的不同参数和配置

    // 生成源对象
    UPROPERTY(BlueprintReadWrite, EditAnywhere, Category = RuntimeGeneration,
              meta = (EditCondition = "GenerationTrigger == EPCGComponentGenerationTrigger::GenerateAtRuntime",
                      EditConditionHides))
    TObjectPtr<UPCGSchedulingPolicyBase> SchedulingPolicy = nullptr;

    // 生成半径覆盖
    UPROPERTY(BlueprintReadWrite, EditAnywhere, Category = RuntimeGeneration,
              meta = (EditCondition = "GenerationTrigger == EPCGComponentGenerationTrigger::GenerateAtRuntime",
                      EditConditionHides))
    bool bOverrideGenerationRadii = false;

    UPROPERTY(BlueprintReadWrite, EditAnywhere, Category = RuntimeGeneration,
              meta = (EditCondition = "GenerationTrigger == EPCGComponentGenerationTrigger::GenerateAtRuntime && bOverrideGenerationRadii",
                      EditConditionHides))
    FPCGRuntimeGenerationRadii GenerationRadii;

    // 运行时生成源
    UPROPERTY(BlueprintReadOnly, EditAnywhere, NoClear, Category = RuntimeGeneration,
              meta = (EditCondition = "GenerationTrigger == EPCGComponentGenerationTrigger::GenerateAtRuntime",
                      EditConditionHides))
    TObjectPtr<UObject> InputSource = nullptr;

    // 调度策略实例
    UPROPERTY(BlueprintReadOnly, VisibleAnywhere, Instanced, Category = RuntimeGeneration,
              meta = (EditCondition = "GenerationTrigger == EPCGComponentGenerationTrigger::GenerateAtRuntime",
                      EditConditionHides))
    TObjectPtr<UPCGSchedulingPolicyBase> SchedulingPolicyInstance = nullptr;
};
```

---

## 九、执行流程对比

### 9.1 Editor-time 执行流程

```
用户操作（按 Generate 按钮）
        ↓
GenerateLocal() 被调用
        ↓
ShouldGenerate() 检查条件
        ↓
清理旧资源（可选）
        ↓
执行 PCG Graph（所有节点）
        ↓
从 FPCGGraphCache 中查询缓存结果
        ↓
生成新资源（Actor、Component）
        ↓
将资源添加到 GeneratedResources
        ↓
根据编辑模式保存到关卡
        ↓
完成
```

### 9.2 Runtime 执行流程

```
PCGRuntimeGenScheduler::Tick()
        ↓
遍历所有 GenerationTrigger = GenerateAtRuntime 的组件
        ↓
对于每个生成源（IPCGGenSourceBase）：
    - 调用 SchedulingPolicy→ShouldGenerate()
    - 调用 SchedulingPolicy→CalculatePriority()
        ↓
根据优先级排序
        ↓
逐个生成（异步任务队列）
        ↓
执行 PCG Graph
        ↓
使用 FPCGGraphPerExecutionCache 缓存运行时数据
        ↓
生成资源标记为临时（bMarkedTransientOnLoad = true）
        ↓
资源不保存到关卡
        ↓
TickCleanup() 检查 Cull 条件
        ↓
如果满足清理条件，删除已生成资源
        ↓
重复
```

---

## 十、关键代码位置索引

| 功能 | 文件 | 行号 |
|------|------|------|
| 生成触发枚举 | `PCGComponent.h` | L71-77 |
| 生成方法 | `PCGComponent.h` | L254-258 |
| Runtime 系统检查 | `PCGComponent.h` | L537 |
| 编辑模式限制 | `PCGComponent.h` | L640-641 |
| 资源管理基类 | `PCGManagedResource.h` | L15-100 |
| 全局缓存 | `PCGGraphExecutor.h` | L145 |
| 执行期缓存 | `PCGGraphPerExecutionCache.h` | L82-86 |
| 调度策略基类 | `PCGSchedulingPolicyBase.h` | L37-44 |
| 距离优先级策略 | `PCGSchedulingPolicyDistanceAndDirection.h` | L32-34 |
| 生成源接口 | `PCGGenSourceBase.h` | L21-43 |
| 编辑模式定义 | `PCGCommon.h` | L434-435 |

---

## 十一、总结表格

| 特征 | Editor-time | Runtime |
|------|-------------|---------|
| **生成触发** | GenerateOnLoad / GenerateOnDemand | GenerateAtRuntime |
| **何时执行** | 用户按钮或 Blueprint 调用 | PCGRuntimeGenScheduler 自动调度 |
| **执行方式** | 同步阻塞 | 异步非阻塞 |
| **调度策略** | 无（立即执行） | IPCGSchedulingPolicyBase（距离/方向） |
| **生成源** | 仅编辑器 | IPCGGenSourceBase（如玩家摄像头） |
| **数据持久化** | 保存到 .umap | 临时，不保存 |
| **全局缓存** | FPCGGraphCache（跨执行） | ❌ 无 |
| **执行期缓存** | FPCGGraphCache | FPCGGraphPerExecutionCache（执行后清空） |
| **资源生命周期** | 直到 Cleanup() 或 Clear() | 直到 TickCleanup() 移除 |
| **编辑模式** | Normal / Preview / LoadAsPreview | **强制 Preview** |
| **动态跟踪** | ✅ 支持（RegisterDynamicTracking） | ❌ 不支持 |
| **图形语言** | ✅ **相同** | ✅ **相同** |

---

## 十二、代码示例

### 12.1 检查组件是否为 Runtime 管理

```cpp
// 来自 PCGComponent.h L537
bool UPCGComponent::IsManagedByRuntimeGenSystem() const 
{ 
    return GenerationTrigger == EPCGComponentGenerationTrigger::GenerateAtRuntime; 
}

// 使用示例
if (MyPCGComponent->IsManagedByRuntimeGenSystem())
{
    // 这是 Runtime 组件
    // 不会保存生成的资源
    // 由 PCGRuntimeGenScheduler 自动管理
}
else
{
    // 这是 Editor-time 组件
    // 资源被保存到关卡
    // 可以手动调用 GenerateLocal()
}
```

### 12.2 手动触发 Editor-time 生成

```cpp
// 来自 PCGComponent.h L254
MyPCGComponent->GenerateLocal(
    EPCGComponentGenerationTrigger::GenerateOnDemand,  // 仅用于 OnDemand 生成
    true,  // bForce - 强制重新生成
    EPCGHiGenGrid::Uninitialized,  // 网格配置
    TArray<FPCGTaskId>{}  // 依赖任务
);
```

### 12.3 检查编辑模式

```cpp
// 来自 PCGComponent.h L552
if (MyPCGComponent->IsInPreviewMode())
{
    // 这是预览模式
    // 生成的资源不会被保存
    UE_LOG(LogPCG, Warning, TEXT("In preview mode - resources will not be saved"));
}
else
{
    // 这是正常模式
    // 生成的资源会被保存到关卡
    UE_LOG(LogPCG, Log, TEXT("In normal mode - resources will be saved"));
}
```

---

## 十三、常见问题解答

### Q1：两者使用的图形语言相同吗？

**A**：是的，完全相同。两者都使用 `IPCGElement` 节点和 `UPCGGraph` 结构。在 PCG Graph Editor 中设计的图形可以在两种模式下使用，但**执行逻辑和管理方式完全不同**。

### Q2：为什么 Runtime 资源不被保存？

**A**：为了避免关卡文件膨胀和支持动态生成。Runtime 组件应该能够根据条件随时清理和重新生成内容，而不应该锁定在关卡中。

### Q3：Runtime 如何知道何时应该生成？

**A**：通过 `UPCGSchedulingPolicyBase` 子类（如 `UPCGSchedulingPolicyDistanceAndDirection`）。这些策略基于 `IPCGGenSourceBase`（如玩家摄像头）的位置和方向计算优先级。

### Q4：两种方式的缓存为什么不同？

**A**：
- **Editor-time**：缓存跨执行保留，目的是加速编辑迭代
- **Runtime**：缓存在执行后立即清空，目的是避免内存泄漏和支持动态加载/卸载

### Q5：如何判断一个组件是 Editor-time 还是 Runtime？

**A**：调用 `IsManagedByRuntimeGenSystem()`，或检查 `GenerationTrigger == EPCGComponentGenerationTrigger::GenerateAtRuntime`

---


