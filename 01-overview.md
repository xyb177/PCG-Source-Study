# PCG介绍

## 什么是PCG
PCG（Procedural Content Generation）是 Unreal Engine 5.2 起正式引入的一个强大系统，用于通过规则和算法自动生成关卡内容（如地形细节、植被、建筑、道路、碎石、道具等）。相较于手工摆放物体，PCG 提供了一种高效、可重复、参数化的方式生成复杂世界。

想象你在做一个开放世界的游戏：世界里要有山、有草、有树、有石头。如果每棵树、每根草都要你"手动"去摆放，显然效率会十分低下。这时，PCG 就像是一个"聪明的小工人"，你只要告诉它"在哪个区域""按什么规律"放树，它就自动帮你摆好上千棵树！
——这就是 PCG：让游戏内容自动生成的工具。

## PCG核心思想
- **数据驱动**：生成的结果依据输入数据（地形高度、体积区域、曲线、Splat Map 等）。
- **规则控制**：通过"Graph"节点定义生成逻辑，比如分布规则、采样方式、过滤条件、变换等。
- **可复现性**：随机性可通过种子（Seed）控制，确保相同输入得到相同输出。
- **层级系统**：可以嵌套、组合多个 PCG Graph，实现复杂分布（如树木下长草、草间有石头等）。

你可以把PCG理解成"种东西的系统"：

1. 告诉PCG需要把东西种在哪块土地上（比如一个指定区域）
2. 告诉PCG怎么种（指定规则，比如密一点、稀一点、不要在山坡上）
3. 告诉PCG种植什么东西（草、树、石头等等）
4. 点一下生成，PCG就帮你"撒种 + 长出来"

## PCG 系统的组成部分
PCG 系统实际上是由几个核心模块协同工作的，你可以把它想成一个层次结构：

| 层级 | 主要类型 | 作用说明 |
|------|------------|------------|
| **1️⃣ PCG Graph（图层）** | `UPCGGraph` | 定义"生成逻辑"的节点图（类似蓝图） |
| **2️⃣ PCG Nodes（节点类）** | 各种节点（Sampler, Filter, Spawn, Merge, etc.） | 图中每个步骤的处理单元 |
| **3️⃣ PCG Data（数据层）** | Point Data、Surface Data、Volume Data 等 | 在节点之间流通的数据实体 |
| **4️⃣ PCG Component（组件层）** | `UPCGComponent` | 挂在 Actor 上，驱动 Graph 的执行 |
| **5️⃣ PCG Actor / Volume（运行实体）** | `APCGActor`、`APCGVolume` | 控制生成范围、执行图的载体 |
| **6️⃣ PCG Subsystem（系统管理）** | `UPCGSubsystem` | 管理运行、调度与缓存 |

以下是对每个层级的详细说明：

### 1️⃣ PCG Graph（程序化生成图）
- 即「节点图」，定义生成规则。
- 以节点（如 *Sampler、Filter、Spawn Static Mesh*）连接数据流。
- 每个 Graph 可以单独保存为资源（`.pcg`）文件。
- 可多次被调用（通过组件或其他 Graph 引用）。

📌 类似于蓝图中的"逻辑脚本"，只是处理的是"数据流程"。

### 2️⃣ PCG Nodes（节点）
每个节点表示一次操作，按功能可分为几类：

| 类型 | 示例节点 | 功能 |
|------|-----------|------|
| 输入类 | Surface Sampler、Volume Sampler | 采样地形、体积等生成初始点 |
| 过滤类 | Filter by Tag、Filter by Slope | 过滤点集 |
| 操作类 | Transform Points、Project on Surface | 改变点的位置、朝向等 |
| 合并/分割类 | Merge、Split | 组合多个数据流 |
| 输出类 | Spawn Static Mesh、Spawn Actor | 生成最终场景内容 |
| 调试类 | Debug Points | 可视化调试点云数据 |

每个节点输入输出的都是 **PCG Data（如点集）**。

### 3️⃣ PCG Data（数据）
PCG 系统的"运算材料"，常见数据类型：

| 数据类型 | 说明 |
|-----------|--------|
| **Point Data** | 最常用，表示一组空间点（每个点包含位置信息、旋转、缩放、属性Tag等） |
| **Surface Data** | 表示地形表面或静态网格表面，用来采样点 |
| **Volume Data** | 三维范围数据，用来在体积中生成点 |
| **Attribute Set / Metadata** | 存储点的附属信息，如颜色、高度、随机值等 |
| **其它类型（例如 Spatial Data）** | 用于扩展或自定义生成规则 |

### 4️⃣ PCG Component（组件）
> `UPCGComponent` 挂在 Actor 上，用来驱动 Graph 的执行。

它的职责：
- 选定一个 PCG Graph 资源；
- 控制生成范围（Bounding Box）；
- 根据参数运行 Graph；
- 将生成的内容（Actor / Mesh / Instanced Mesh）放进世界；
- 支持 **编辑器生成** 或 **运行时生成**。

📦 可以把它理解成："蓝图中的脚本组件"，而它运行的是 PCG 图。

### 5️⃣ PCG Actor / Volume（运行载体）
  
**PCG Volume** 是 PCG 系统的重要组成部分之一。  
它是 **PCG 组件（Component）的一个标准载体 Actor**。

| 类型 | 类名 | 作用 |
|------|-------|------|
| **APCGActor** | 通用的 PCG 执行体 | 挂载 PCGComponent，可执行任意 Graph |
| **APCGVolume** | 继承自 `APCGActor` | 多了一个"Volume 体积组件"，可以定义生成区域 |

**PCG Volume 的作用**：
- 用一个三维 Volume（盒子）明确生成范围；
- 里面的 PCG Graph 只处理 Volume 空间内的数据；
- 可视化调试生成边界；
- 常用于局部生成森林、建筑群、草地等内容。

📌 你可以理解为：
> **PCG Volume = 「带体积范围的 PCG Actor」**。

它是最常用的入口资产之一，尤其在关卡编辑中。

### 6️⃣ PCG Subsystem（子系统管理层）
 `UPCGSubsystem` 是引擎级的管理模块。

功能包括：
- 统一调度所有 PCGComponent 的执行；
- 管理数据缓存；
- 处理运行时生成 / 销毁；
- 支持多线程异步生成；
- 与 World Partition、Streaming System 协作。

平时你不会直接操作它，但它保证整个 PCG 框架高效运行。

## PCG 工作流程
使用 PCG 生成内容的基本流程如下：

```mermaid
graph TD
    A[创建 PCG Graph] --> B[准备输入数据]
    B --> C[设置 PCG Component]
    C --> D[配置参数]
    D --> E[预览和生成]
    E --> F[烘焙结果]
    F --> G[运行时使用]
```

1. **创建 PCG Graph**：在 Unreal Editor 中创建新的 PCG Graph 资产，设计生成逻辑。通过连接节点定义采样、过滤、变换和生成规则。

2. **准备输入数据**：配置输入数据，如地形 Actor、曲线、边界盒或自定义数据资产。这些数据将驱动生成过程。

3. **设置 PCG Component**：在场景中创建一个 Actor，并添加 PCG Component。指定要使用的 PCG Graph，并定义生成区域（例如，通过体积或边界）。

4. **配置参数**：调整 PCG Graph 和 Component 的参数，如密度、随机种子、过滤条件等，以控制生成结果。

5. **预览和生成**：在编辑器中运行 PCG Component，实时预览生成的内容。必要时迭代调整 Graph 或参数。

6. **烘焙结果**：对于静态内容，可以烘焙（Bake）生成结果，将其转换为永久的场景对象，以提高运行时性能。

7. **运行时使用**：在游戏运行时，可以动态触发 PCG 生成，例如用于随机地图或程序化关卡。

通过遵循这些步骤，您可以高效地创建复杂、动态的世界内容。

## PCG 的优势与应用场景
### 优势
- **高效性**：自动生成大量内容，节省手工摆放时间。
- **灵活性**：通过参数调整快速迭代设计。
- **可复现性**：种子控制确保一致性，便于调试和版本控制。
- **可扩展性**：支持嵌套和组合，实现复杂场景。
- **性能优化**：支持烘焙和运行时生成，适应不同需求。

### 应用场景
- **开放世界游戏**：生成植被、道路、建筑群。
- **随机关卡**：动态创建地图、迷宫或地牢。
- **环境细节**：添加碎石、道具、装饰物。
- **原型开发**：快速测试关卡布局和密度。





## 总结
PCG 是 Unreal Engine 中强大的工具，让开发者专注于创意而非重复劳动。通过掌握其组成部分和工作流程，您可以创造出丰富、多样的游戏世界。

## 参考资源
- [UE PCG项目源码全拆解](https://zhuanlan.zhihu.com/p/1990473018858808349) 
- [UE5中的PCG —— PCG in UE5](https://zhuanlan.zhihu.com/p/636291504) 
- [UE5中的PCG进阶 —— Advanced PCG in UE5](https://zhuanlan.zhihu.com/p/638790748) 
- [UE5.7中的PCG新增内容](https://dev.epicgames.com/documentation/zh-cn/unreal-engine/unreal-engine-5-7-release-notes#%E7%A8%8B%E5%BA%8F%E5%8C%96%E5%86%85%E5%AE%B9%E7%94%9F%E6%88%90%EF%BC%88pcg%EF%BC%89)
- [UE5.7中的PCG实验性功能](https://dev.epicgames.com/documentation/zh-cn/unreal-engine/procedural-content-generation-pcg-biome-core-and-sample-plugins-reference-guide-in-unreal-engine)
- [UE5.6与5.7的PCG对比](https://80.lv/articles/what-s-new-in-pcg-in-ue5-6-ue5-7)
- [UE PCG教程](https://www.bilibili.com/video/BV1qf11BzEns?spm_id_from=333.788.videopod.sections&vd_source=e21bda213f3fb8ef6d78ed44ebf098d3&p=10)





