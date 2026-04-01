## PCG 场景变化追踪机制

本文档是以学习为目的，以知乎大佬Helo的[UE5：PCG系统运行解析（二）](https://zhuanlan.zhihu.com/p/23377360439) 为基础 ，探索Unreal Engine 5.7.3 中的PCG 是如何运行的。

PCG 通过 `Tracking` 机制来监听场景中与生成结果相关的变化。作为 Procedural Content Generation Framework 的核心部分，PCG Tracking 的职责是：**追踪 PCG Graph 生成内容所依赖的场景对象或数据，并在这些依赖发生变化时通知系统重新生成**。

### 核心工作流程

PCG Tracking 的工作流程可分为四个关键阶段：

| 阶段 | 名称 | 说明 |
|------|------|------|
| ① | 依赖注册 (Dependency Registration) | 建立 PCG 内容与场景对象的依赖关系图 |
| ② | 变化监测 (Change Detection) | 捕获场景中被依赖对象的变化事件 |
| ③ | 脏标记与调度 (Dirty Marking & Scheduling) | 将受影响的 PCG 节点或组件标记为待重生成，并调度执行 |
| ④ | 重新生成 (Regeneration / Refresh) | 根据最新场景数据重新计算并生成程序化结果 |

### 核心执行类：FPCGActorAndComponentMapping

`FPCGActorAndComponentMapping` 是 Tracking 机制的实际执行层，作为 **PCG Subsystem** 的一部分，主要职责包括：

- **建立 PCG 组件与分区 Actor 的映射关系**：将任务从原始 PCG 组件分派到对应的本地分区组件
- **追踪未分区的 PCG 组件**：处理这些组件中的 Actor 追踪需求
- **监听场景 Actor 变化**：检测并响应相关 Actor 的变化，标记或刷新受影响的 PCG 组件

该类借助 `FPCGSelectionKey` 来记录 Actor 与 PCGComponent 的对应关系，在 Tracking 通知阶段通过该 Key 快速定位、通知并驱动相关组件更新。

---

## 一、依赖注册阶段

### Tracking 注册流程

当 PCGComponent 在场景中生成时，会触发 `UPCGComponent::OnRegister()` 函数。若为首次注册，最终会调用 `FPCGActorAndComponentMapping::RegisterTracking()`。
##### PCGActorAndComponentMapping.cpp
```c++ 
void FPCGActorAndComponentMapping::RegisterTracking(UPCGComponent* InComponent)
{
	// Discard BP templates, local components and invalid component
	if (!IsValid(InComponent) || !InComponent->GetOwner() || InComponent->GetOwner()->IsA<APCGPartitionActor>())
	{
		return;
	}

	AActor* ComponentOwner = InComponent->GetOwner();

	// If we have no owner, we might be in a BP so don't track
	if (!ComponentOwner)
	{
		return;
	}

	UWorld* World = GetWorld();
	check(World);

	// Components owner needs to be always tracked
	AlwaysTrackedKeysToComponentsMap.FindOrAdd(FPCGSelectionKey(EPCGActorFilter::Self)).Add(InComponent);

	UpdateTracking(InComponent, /*bInShouldDirtyActors=*/ false);
}
```
#### 注册逻辑分析

**第一步：自身注册**

PCGComponent 首先将自己注册到 `AlwaysTrackedKeysToComponentsMap`。这个映射表只包含 `FPCGSelectionKey(EPCGActorFilter::Self)` 键，其作用是在 `OnObjectChanged()` 函数中快速收集附属在对象自身的 PCGComponent。

这一步至关重要：当某个 Actor 或对象发生变化时，系统不仅要关注与其相关的其他对象，更要确保该对象自身的 PCGComponent 也得到更新。只要 PCGComponent 未被注销，其在 `AlwaysTrackedKeysToComponentsMap` 中的条目就会一直保留。

**第二步：动态追踪注册**

随后调用 `UpdateTracking()` 函数，从 PCGComponent 收集所有相关的 `FPCGSelectionKey`，并注册到 `CulledTrackedKeysToComponentsMap` 中。

需要注意的是，在首次注册时，这个函数实际上无法收集到任何内容，因为 PCGComponent 还未正式运行。只有当 PCG-Graph 执行过一次后，相关的 `FPCGSelectionKey` 才会被添加到 `CulledTrackedKeysToComponentsMap` 中。

---

## 二、追踪键更新阶段

### 静态追踪键管理

UPCGComponent 维护一个 `StaticallyTrackedKeysToSettings` 变量，由 `UpdateTrackingCache()` 方法负责更新。该方法在以下时机触发：

- PCGComponent 加载或导入时
- 编辑器值修改或撤销事务后
- PCG-Graph 发生变化或 PCGComponent 更换 Graph 时

与运行循环中的自动更新不同，静态追踪键只在这些特定事件发生时更新。

`UpdateTrackingCache()` 的工作流程：

1. 从 PCG 图表提取所有需要跟踪的 Key
2. 若图表使用 Landscape，将其加入跟踪列表（始终剔除）
3. 比较新旧 Tracking Keys，检测变化：
   - Key 本身变化 → 添加到 ChangedKeys
   - Culling 状态变化 → 添加到 ChangedKeys
   - 移除的 Key → 也要追踪
4. 更新缓存并返回是否发生变化

### 动态追踪键管理

PCG 执行节点在运行时可通过 `RegisterDynamicTracking()` 注册新的跟踪依赖。当 `PostProcessGraph()` 被调用时，`UpdateDynamicTracking()` 函数启动追踪更新流程。

**更新流程：**

1. **收集变化信息**：PCGComponent 执行完毕后，收集 PCG-Graph 中发生变化的 `FPCGSelectionKey` 信息（ChangeKeys）
2. **比对检测**：将新的 Key 信息与旧有的 `DynamicallyTrackedKeysToSettings` 进行比对，找出发生变化的 Key
3. **更新映射表**：根据变化的 Key，更新 `FPCGActorAndComponentMapping` 中的两张映射表（`CulledTrackedKeysToComponentsMap` 和 `AlwaysTrackedKeysToComponentsMap`）
4. **保存状态**：将新的 Key 信息移动到 `DynamicallyTrackedKeysToSettings` 中，供下一次比对使用

每次 PCGComponent 更新完毕后，`FPCGActorAndComponentMapping` 中的映射表也会相应更新。

---

## 三、变化监测与触发阶段

### 触发机制

当 `AlwaysTrackedKeysToComponentsMap` 和 `CulledTrackedKeysToComponentsMap` 都已建立后，`FPCGActorAndComponentMapping` 拥有了足够的信息来关联场景中的 Actor 与 PCGComponent。

Tracking 的运行逻辑集中在 `OnObjectChanged()` 函数中，以下事件会触发 Tracking 执行：

- Actor 或 Landscape 发生变化
- PCGComponent 执行 Generate 或 Cleanup 操作
- PCG-Graph 发生编译

### 变化处理流程

#### 核心函数：OnObjectChanged

`OnObjectChanged()` 是 Tracking 系统的核心事件处理函数，负责响应对象变化并更新相关的追踪数据。

```c++
void FPCGActorAndComponentMapping::OnObjectChanged(UObject* InObject, const EChangedObjectReason InChangeReason, const FActorPreviousData* InPreviousData, const UObject* InOriginatingChangeObject)
{
	TRACE_CPUPROFILER_EVENT_SCOPE(FPCGActorAndComponentMapping::OnObjectChanged);

	// Discard everything related to self for actor added/delete and changes coming from a PCG Component.
	const bool bNoRefreshOwner = InChangeReason == EChangedObjectReason::ActorAdded
		|| InChangeReason == EChangedObjectReason::ActorDeleted
		|| InChangeReason == EChangedObjectReason::PCGComponentGenerated;

	// Nothing to do if we track nothing or there is no object.
	if (!InObject || (CulledTrackedKeysToComponentsMap.IsEmpty() && AlwaysTrackedKeysToComponentsMap.IsEmpty()))
	{
		return;
	}

	// Don't react to what the PCG Component is already reacting to.
	static const TArray<const UClass*> ExcludedClasses =
	{
		UPCGComponent::StaticClass()
	};

	if (Algo::AnyOf(ExcludedClasses, [InObject](const UClass* Class) -> bool { return InObject->IsA(Class); }))
	{
		return;
	}

	const AActor* Actor = Cast<AActor>(InObject);

	ensure(!Actor || Actor->GetWorld() == GetWorld());

	TSet<FName> RemovedTags;
	if (Actor && InPreviousData && !InPreviousData->Get<1>().IsEmpty())
	{
		RemovedTags = InPreviousData->Get<1>().Difference(TSet<FName>(Actor->Tags));
	}

	FPCGSelectionKey SelectionKey = FPCGSelectionKey::CreateFromObjectPtr(InObject);
	
	TArray<FBox, TInlineAllocator<2>> Bounds;
	const FBox ActorBounds = Actor ? PCGHelpers::GetActorBounds(Actor, /*bIgnorePCGCreatedComponents=*/false) : FBox{ EForceInit::ForceInit };
	Bounds.Add(ActorBounds);
	// Also provide previous bounds if we do have previous data
	if (InPreviousData)
	{
		const FBox& PreviousBounds = InPreviousData->Get<0>();
		if (PreviousBounds.IsValid && !PreviousBounds.Equals(ActorBounds))
		{
			Bounds.Add(PreviousBounds);
		}
	}

	OnSelectionKeyChanged(SelectionKey, InOriginatingChangeObject, RemovedTags, bNoRefreshOwner, Bounds);
}
```

#### 执行流程详解

**步骤 1：性能追踪与条件判断**

```c++
TRACE_CPUPROFILER_EVENT_SCOPE(FPCGActorAndComponentMapping::OnObjectChanged);

const bool bNoRefreshOwner = InChangeReason == EChangedObjectReason::ActorAdded
	|| InChangeReason == EChangedObjectReason::ActorDeleted
	|| InChangeReason == EChangedObjectReason::PCGComponentGenerated;
```

- `TRACE_CPUPROFILER_EVENT_SCOPE` 记录函数执行时间，便于性能分析
- `bNoRefreshOwner` 标志判断是否需要刷新 Owner：
  - `ActorAdded`：Actor 被添加到场景
  - `ActorDeleted`：Actor 被从场景删除
  - `PCGComponentGenerated`：变化由 PCG 组件生成引起
  - 这三种情况下设置为 `true`，跳过 Owner 刷新

**步骤 2：快速路径检查**

```c++
if (!InObject || (CulledTrackedKeysToComponentsMap.IsEmpty() && AlwaysTrackedKeysToComponentsMap.IsEmpty()))
{
	return;
}
```

- 若无变化对象或两个映射表都为空，直接返回
- 这是一个重要的性能优化，避免不必要的处理

**步骤 3：排除特定类型**

```c++
static const TArray<const UClass*> ExcludedClasses = { UPCGComponent::StaticClass() };

if (Algo::AnyOf(ExcludedClasses, [InObject](const UClass* Class) -> bool { return InObject->IsA(Class); }))
{
	return;
}
```

- 排除 `UPCGComponent` 类的变化，避免重复响应

**步骤 4：提取 Actor 信息**

```c++
const AActor* Actor = Cast<AActor>(InObject);
ensure(!Actor || Actor->GetWorld() == GetWorld());

TSet<FName> RemovedTags;
if (Actor && InPreviousData && !InPreviousData->Get<1>().IsEmpty())
{
	RemovedTags = InPreviousData->Get<1>().Difference(TSet<FName>(Actor->Tags));
}
```

- 尝试将对象转换为 Actor
- 验证 Actor 所属的 World 是否匹配
- 计算被移除的标签集合

**步骤 5：生成选择键与计算边界**

```c++
FPCGSelectionKey SelectionKey = FPCGSelectionKey::CreateFromObjectPtr(InObject);

TArray<FBox, TInlineAllocator<2>> Bounds;
const FBox ActorBounds = Actor ? PCGHelpers::GetActorBounds(Actor, /*bIgnorePCGCreatedComponents=*/false) : FBox{ EForceInit::ForceInit };
Bounds.Add(ActorBounds);
if (InPreviousData)
{
	const FBox& PreviousBounds = InPreviousData->Get<0>();
	if (PreviousBounds.IsValid && !PreviousBounds.Equals(ActorBounds))
	{
		Bounds.Add(PreviousBounds);
	}
}
```

- 根据对象指针生成唯一的 `SelectionKey`
- 获取当前边界，若为 Actor 则包含所有组件
- 若存在先前数据且边界发生变化，同时记录上一帧的边界
- 这确保了影响范围的完整性

**步骤 6：提交变化信息**

```c++
OnSelectionKeyChanged(SelectionKey, InOriginatingChangeObject, RemovedTags, bNoRefreshOwner, Bounds);
```

调用 `OnSelectionKeyChanged()` 处理变化，传递以下信息：

| 参数 | 含义 |
|------|------|
| `SelectionKey` | 发生变化的对象在 PCG 系统中的唯一标识 |
| `InOriginatingChangeObject` | 导致变化的来源对象 |
| `RemovedTags` | 被移除的标签集合 |
| `bNoRefreshOwner` | 是否需要刷新 Owner |
| `Bounds` | 对象的影响范围（包括当前和上一帧） |
