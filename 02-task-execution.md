
## PCG 系统运行解析

本文档是以学习为目的，以知乎大佬Helo的[UE5：PCG系统运行解析（一）](https://zhuanlan.zhihu.com/p/23016809771) 为基础 ，探索Unreal Engine 5.7.3 中的PCG 是如何运行的。

PCG 系统的运转核心是 `UPCGSubsystem` 子系统。其中 `UPCGSubsystem::Tick()` 方法是整个系统的"心跳"，驱动所有 PCG 相关的任务调度和执行。

### 第一步：子系统主循环

#### UPCGSubsystem::Tick() 方法

```c++
void UPCGSubsystem::Tick(float DeltaSeconds)
{
	TRACE_CPUPROFILER_EVENT_SCOPE(UPCGSubsystem::Tick);
	LLM_SCOPE_BYTAG(PCG);

	Super::Tick(DeltaSeconds);

	ExecuteBeginTickActions();

#if WITH_EDITOR
	PerActorConstructionScriptSourceComponents.Empty();
#endif

	if (!bHasTickedOnce)
	{
#if WITH_EDITOR
		if (PCGSubsystemConsole::CVarRebuildLandscapeOnPIE.GetValueOnAnyThread() && PCGHelpers::IsRuntimeOrPIE())
		{
			BuildLandscapeCache(/*bQuiet=*/true, /*bForceBuild=*/false);
		}
#endif

		bHasTickedOnce = true;
	}

	// Lose references to landscape cache as needed
	// This will also initialize the cache if it isn't already so needs to happen before the GraphExecutor->Executor call
	if (PCGWorldActor && GetLandscapeCache())
	{
		GetLandscapeCache()->Tick(DeltaSeconds);
	}

	// Base subsystem can modify end time
	const double EndTime = IPCGBaseSubsystem::Tick();
	
	ActorAndComponentMapping->Tick();

	if (PCGWorldActor)
	{
		RuntimeGenScheduler->Tick(PCGWorldActor, EndTime);
	}
}
```

#### 执行流程分析

**步骤 1：执行 Tick 前置操作**

```c++
ExecuteBeginTickActions();
```

在 Tick 开始前执行注册的前置操作。可通过 `RegisterBeginTickAction()` 方法注册自定义函数，在此处插入自定义逻辑。

**步骤 2：清理构造脚本组件引用**

```c++
#if WITH_EDITOR
	PerActorConstructionScriptSourceComponents.Empty();
#endif
```

清空 `PerActorConstructionScriptSourceComponents` 数组中的 Actor 构造脚本组件引用。这样做的好处：
- 减少运行时不必要的内存占用
- 防止意外引用过期的组件导致错误

**步骤 3：首次 Tick 时初始化地形缓存**

```c++
if (!bHasTickedOnce)
{
	if (PCGSubsystemConsole::CVarRebuildLandscapeOnPIE.GetValueOnAnyThread() && PCGHelpers::IsRuntimeOrPIE())
	{
		BuildLandscapeCache(/*bQuiet=*/true, /*bForceBuild=*/false);
	}
	bHasTickedOnce = true;
}
```

在首次 Tick 时，检查是否需要构建地形缓存。若启用了 `CVarRebuildLandscapeOnPIE` 且处于运行时或 PIE 模式，则调用 `BuildLandscapeCache()` 初始化地形相关缓存。

**步骤 4：更新地形缓存**

```c++
if (PCGWorldActor && GetLandscapeCache())
{
	GetLandscapeCache()->Tick(DeltaSeconds);
}
```

检查子系统是否绑定了有效的 `PCGWorldActor` 和 Landscape Cache，然后更新地形缓存逻辑。

**步骤 5：执行 PCG 任务**

```c++
const double EndTime = IPCGBaseSubsystem::Tick();
```

调用基础子系统的 Tick 方法，这是 PCG 任务执行的入口。与之前版本不同，5.7.3 将 `GraphExecutor->Execute()` 集成到了 `IPCGBaseSubsystem::Tick()` 中。

**步骤 6：监测场景变化**

```c++
ActorAndComponentMapping->Tick();
```

监测场景中 Actor/Component 的增删变化，更新映射表。例如当有新 Actor 被加载或销毁时，及时更新追踪信息。

**步骤 7：调度生成任务**

```c++
if (PCGWorldActor)
{
	RuntimeGenScheduler->Tick(PCGWorldActor, EndTime);
}
```

计算生成调度优先级，并将任务提交给 `IPCGBaseSubsystem` 执行。
### 第二步：基础子系统执行

#### IPCGBaseSubsystem::Tick() 方法

```c++
double IPCGBaseSubsystem::Tick()
{
	double EndTime = GetTickEndTime();

	// If we have any tasks to execute, schedule some
	if (GraphExecutor)
	{
		GraphExecutor->Execute(EndTime);
	}

	return EndTime;
}
```

该方法获取当前帧的时间预算，然后调用 `GraphExecutor->Execute()` 执行所有待处理的 PCG 任务。

### 第三步：图形执行管线

PCG 图本质上是一个任务调度系统，每个节点代表一个任务。`FPCGGraphExecutor::Execute()` 负责任务的分解、调度、执行和资源管理。

#### 执行管线概览

整个图形执行管线的流程如下：

1. **任务入口**：新任务通过 `ScheduledTasks` 进入执行管线
2. **任务依赖**：每个任务的输入依赖于其他任务的输出
3. **任务处理**：`ProcessScheduledTasks` 在 GameThread 或 WorkerThread 上处理任务
   - WorkerThread：尝试获取锁，失败则跳过（机会型调度）
   - GameThread：等待直到获取锁（ScheduleLock）

#### 任务队列转移

**第一阶段：调度处理**

`ProcessScheduledTasks` 将 `ScheduledTasks` 转移到相应队列：

| 条件 | 目标队列 | 说明 |
|------|--------|------|
| 等待其他任务输入 | `Tasks` | 任务依赖未满足 |
| 已准备好执行 | `ReadyTasks` | 调用 `SetupTask` 进行设置 |

**SetupTask 的工作：**
- 构建任务输入和 FPCGGraphElement
- 若任务在 GameThread 或允许在 WorkerThread 执行，调用 `PrepareForExecute`
- `PrepareForExecute` 查询缓存，若有有效输出则创建 FPCGContext

**第二阶段：准备与激活**

`ExecuteScheduling` 处理 `ReadyTasks`：

- **锁获取**：
  - WorkerThread：尝试获取锁，失败则跳过
  - GameThread：等待直到获取锁（LiveTasksLock）

- **队列转移条件**：`ReadyTasks` → `ActiveTasks / ActiveTasksGameThreadOnly`
  - `bHasDonePrepareForExecute` 标志为 true，或
  - 能够在任务上运行 `PrepareForExecute`

**第三阶段：执行**

- **GameThread**：执行 `ActiveTasksGameThreadOnly` 或 `ActiveTasks`，耗尽时间预算
- **WorkerThread**：为允许在 GameThread 外运行的 `ActiveTasks` 生成新的 UE::Tasks

**第四阶段：完成处理**

任务执行完成后（返回 true）：

1. 调用 `StoreResults`：存储任务结果
2. 调用 `QueueNextTasks`：将依赖满足的任务移至 `ReadyTasks`
3. 若 `bPaused` 为 true，移至 `PausedTasks`

**暂停任务管理**

- `PausedTasks` 每帧检查一次，判断是否可恢复
- 其他任务完成时也会重新检查 `PausedTasks`

#### 缓存机制

**缓存命中流程**

当 `PrepareForExecute` 查询到有效缓存结果时：
- 直接调用 `StoreResults` 和 `QueueNextTasks`
- 跳过实际执行环节（`ProcessCachedResults`）
- 若任务被标记为调试模式，仍走正常管线但跳过执行调用

**缓存数据管理**

`CachingResults` 保存从缓存读取但未移至 `TaskOutputs` 的 PCG 数据的 GC 引用。

#### 性能控制变量

| CVar | 说明 |
|------|------|
| `pcg.GraphMultithreading` | 启用执行管线多线程 |
| `pcg.Graph.MaxWorkerTasks` | 限制可启动的 UE::Tasks 数量 |
| `pcg.DisableAsyncTimeSlicing` | 禁用异步任务的时间片划分 |
| `pcg.Async.OutOfTickBudgetInMilliseconds` | 异步任务时间片预算（毫秒） |
| `pcg.DisableAsyncTimeSlicingOnGameThread` | 禁用 GameThread 时间片划分 |


### 第四步：图形执行器核心逻辑

#### FPCGGraphExecutor::Execute() 方法

```c++
void FPCGGraphExecutor::Execute(double& InOutEndTime)
{
	TRACE_CPUPROFILER_EVENT_SCOPE(FPCGGraphExecutor::Execute);

#if WITH_EDITOR

	{
		FPCGExcludeScopeFromTickBudget Exclusion(InOutEndTime);

		const bool bIsEditorWorld = !World || !World->IsGameWorld();

		if (PCGSystemSwitches::CVarPausePCGExecution.GetValueOnAnyThread() || (bIsEditorWorld && GEditor && GEditor->IsTransactionActive() && PCGGraphExecutor::CVarPausePCGExecutionWhileTransactionActive.GetValueOnAnyThread()))
		{
			UpdateGenerationNotification();
			return;
		}
	}
#endif // WITH_EDITOR

	const double StartTime = FPlatformTime::Seconds();
	const double Budget = FMath::Max(0.0, InOutEndTime - StartTime);

	const double ProcessScheduledTasksBudgetPercentage = 0.3;
	const double ProcessScheduledTasksEndTime = StartTime + Budget * ProcessScheduledTasksBudgetPercentage;

	ProcessScheduledTasks(ProcessScheduledTasksEndTime);

	const double ProcessScheduledTasksTime = FPlatformTime::Seconds() - StartTime;
	
#if WITH_EDITOR
	{
		FPCGExcludeScopeFromTickBudget Exclusion(InOutEndTime);

		UpdateGenerationNotification();
	}
#endif // WITH_EDITOR
				
	bool bContinueExecute = GetNonScheduledRemainingTaskCount() > 0;
	bool bFirstLoop = true;

#if WITH_EDITOR
	const bool bOnWorldGenerationProcessBroadcasted = bContinueExecute && World && !World->IsGameWorld();
	if (bOnWorldGenerationProcessBroadcasted)
	{
		FEditorDelegates::OnPreWorldGenerationProcess.Broadcast(World);
	}
#endif // WITH_EDITOR

	while ((bFirstLoop || (FPlatformTime::Seconds() < InOutEndTime)) && bContinueExecute)
	{
		TSharedPtr<FPCGGraphActiveTask> MainThreadTask;
		bContinueExecute = ExecuteScheduling(InOutEndTime, &MainThreadTask, /*bForceCheckPausedTasks=*/bFirstLoop);
		bFirstLoop = false;

		if (MainThreadTask)
		{
			TRACE_CPUPROFILER_EVENT_SCOPE(FPCGGraphExecutor::Execute::ExecuteMainThreadTask);
#if WITH_EDITOR
			const bool bIsDone = (MainThreadTask->bIsBypassed || MainThreadTask->bWasCancelled || MainThreadTask->Element->Execute(MainThreadTask->Context.Get()));
#else
			const bool bIsDone = (MainThreadTask->bWasCancelled || MainThreadTask->Element->Execute(MainThreadTask->Context.Get()));
#endif
			PostTaskExecute(MainThreadTask, bIsDone);
		}
	}

	ExecuteTasksEnded();

#if WITH_EDITOR
	if (bOnWorldGenerationProcessBroadcasted)
	{
		FEditorDelegates::OnPostWorldGenerationProcess.Broadcast(World);
	}
#endif // WITH_EDITOR
}
```

#### 代码分段解析

##### 1. 编辑器模式下的暂停检查
```c++
#if WITH_EDITOR
{
    FPCGExcludeScopeFromTickBudget Exclusion(InOutEndTime);

    const bool bIsEditorWorld = !World || !World->IsGameWorld();

    if (PCGSystemSwitches::CVarPausePCGExecution.GetValueOnAnyThread() || 
        (bIsEditorWorld && GEditor && GEditor->IsTransactionActive() && 
         PCGGraphExecutor::CVarPausePCGExecutionWhileTransactionActive.GetValueOnAnyThread()))
    {
        UpdateGenerationNotification();
        return;
    }
}
#endif
```

**暂停条件判断**

在编辑器中，满足以下任一条件时将暂停执行：

1. **全局暂停开关**：`CVarPausePCGExecution` 启用
2. **事务操作中断**：编辑器场景中用户正在进行事务操作（移动、撤销、重做等），且 `CVarPausePCGExecutionWhileTransactionActive` 启用

暂停前调用 `UpdateGenerationNotification()` 更新用户通知。这样做的目的是防止 PCG 生成与编辑器操作冲突。

---

##### 2. 计算执行预算与限制
```c++
const double StartTime = FPlatformTime::Seconds();
const double Budget = FMath::Max(0.0, InOutEndTime - StartTime);

const double ProcessScheduledTasksBudgetPercentage = 0.3;
const double ProcessScheduledTasksEndTime = StartTime + Budget * ProcessScheduledTasksBudgetPercentage;
```

**时间预算分配**

| 变量 | 含义 |
|------|------|
| `StartTime` | 函数开始执行的时间戳 |
| `InOutEndTime` | 外部传入的截止时间戳 |
| `Budget` | 总预算时间 = `InOutEndTime - StartTime` |
| `ProcessScheduledTasksBudgetPercentage` | 30% 时间分配给调度任务处理 |

这样的分配确保调度任务和主线程任务都有充足的时间预算。

---

##### 3. 调度主要任务
```c++
ProcessScheduledTasks(ProcessScheduledTasksEndTime);
const double ProcessScheduledTasksTime = FPlatformTime::Seconds() - StartTime;
```

`ProcessScheduledTasks` 处理已安排的任务，通过时间分片机制将资源密集型任务分布在多个调度周期中执行，防止单帧卡顿。随后记录调度耗时。

---

##### 4. 检查非调度任务
```c++
bool bContinueExecute = GetNonScheduledRemainingTaskCount() > 0;
bool bFirstLoop = true;
```

- `GetNonScheduledRemainingTaskCount()`：获取未调度的剩余任务数
- `bContinueExecute`：判断是否有非调度任务需要执行（如运行时动态任务）
- `bFirstLoop`：确保至少执行一次循环，即使时间已超预算

---

##### 5. 广播编辑器世界生成事件
```c++
#if WITH_EDITOR
const bool bOnWorldGenerationProcessBroadcasted = bContinueExecute && World && !World->IsGameWorld();
if (bOnWorldGenerationProcessBroadcasted)
{
    FEditorDelegates::OnPreWorldGenerationProcess.Broadcast(World);
}
#endif
```

在编辑器中，若编辑器场景需要生成程序化内容，广播 `OnPreWorldGenerationProcess` 事件。这允许其他系统在生成前进行准备（如更新材质、重布置对象等）。

---

##### 6. 核心循环：执行调度任务

```cpp
while ((bFirstLoop || (FPlatformTime::Seconds() < InOutEndTime)) && bContinueExecute)
{
    TSharedPtr<FPCGGraphActiveTask> MainThreadTask;
    bContinueExecute = ExecuteScheduling(InOutEndTime, &MainThreadTask, /*bForceCheckPausedTasks=*/bFirstLoop);
    bFirstLoop = false;

    if (MainThreadTask)
    {
        TRACE_CPUPROFILER_EVENT_SCOPE(FPCGGraphExecutor::Execute::ExecuteMainThreadTask);

#if WITH_EDITOR
        const bool bIsDone = (MainThreadTask->bIsBypassed || MainThreadTask->bWasCancelled || MainThreadTask->Element->Execute(MainThreadTask->Context.Get()));
#else
        const bool bIsDone = (MainThreadTask->bWasCancelled || MainThreadTask->Element->Execute(MainThreadTask->Context.Get()));
#endif

        PostTaskExecute(MainThreadTask, bIsDone);
    }
}
```

**循环执行条件**

循环继续的条件：
- 首次循环（`bFirstLoop == true`），或
- 当前时间未超过预算（`FPlatformTime::Seconds() < InOutEndTime`），且
- 仍有任务待执行（`bContinueExecute == true`）

**任务分配与执行**

1. **`ExecuteScheduling` 分配**：
   - 确定任务在主线程还是子线程执行
   - 返回主线程任务（若存在）
   - 返回是否仍有任务未执行

2. **主线程任务执行**：
   - 调用 `Element->Execute()` 执行任务
   - 编辑器模式下可跳过某些任务（`bIsBypassed`）
   - 调用 `PostTaskExecute()` 处理后续逻辑（清理资源、触发依赖任务）

---

##### 7. 任务完成与清理

```c++
ExecuteTasksEnded();

#if WITH_EDITOR
if (bOnWorldGenerationProcessBroadcasted)
{
    FEditorDelegates::OnPostWorldGenerationProcess.Broadcast(World);
}
#endif
```

**任务完成处理**

1. `ExecuteTasksEnded()`：执行任务完成的清理逻辑
2. `OnPostWorldGenerationProcess.Broadcast()`：广播生成完成事件，允许其他系统更新状态（刷新场景、重新布局资源等）

---

## 执行流程总结

PCG 系统的完整执行流程可概括为以下步骤：

```
UPCGSubsystem::Tick()
    ↓
ExecuteBeginTickActions()          [前置操作]
    ↓
清理构造脚本组件引用
    ↓
初始化地形缓存（首次）
    ↓
更新地形缓存
    ↓
IPCGBaseSubsystem::Tick()          [任务执行入口]
    ↓
FPCGGraphExecutor::Execute()       [核心执行器]
    ├─ 编辑器暂停检查
    ├─ 时间预算分配
    ├─ ProcessScheduledTasks()     [处理调度任务]
    ├─ ExecuteScheduling()         [分配任务到线程]
    ├─ 执行主线程任务
    └─ 任务完成清理
    ↓
ActorAndComponentMapping->Tick()   [监测场景变化]
    ↓
RuntimeGenScheduler->Tick()        [调度生成任务]
```



