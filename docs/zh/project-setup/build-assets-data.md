<!--
 * @Author: Melon66 961255554@qq.com
 * @Date: 2026-07-19 19:56:05
 * @LastEditors: Melon66 961255554@qq.com
 * @LastEditTime: 2026-07-19 20:03:00
 * @FilePath: \Documentation\docs\zh\project-setup\build-assets-data.md
 * @Description: 
-->
# 建筑数据资产

`Building Data Asset` 用于定义一种可建造建筑的完整配置，包括界面信息、渲染方式、预览网格体、放置规则、成本、特效和初始实体数据。

每一种建筑通常对应一个独立的 `Building Data Asset`。

例如：

```text
DA_Foundation_Wood
DA_Wall_Wood
DA_Roof_Wood
DA_Workbench
```

## 创建 Building Data Asset

在 Content Browser 中打开：

```text
Add → Miscellaneous → Data Asset
```

选择：

```text
Building Data Asset
```

创建完成后，可以在 Details 面板中配置建筑数据。

## UI

UI 设置用于控制建筑在建造菜单中的显示方式。

| 设置项 | 说明 |
|---|---|
| `Sort Index` | 建筑在建造菜单中的排序值。 |
| `Display Name` | 建筑在 UI 中显示的本地化名称。 |
| `Icon` | 建筑在建造菜单中显示的图标。 |

### Sort Index

`Sort Index` 用于控制同一分类中建筑的显示顺序。

数值较小的建筑通常显示在前面。

例如：

| 建筑 | Sort Index |
|---|---:|
| 木制地基 | `0` |
| 木制墙体 | `10` |
| 木制屋顶 | `20` |

## Rendering

渲染设置用于决定建筑在运行时使用 HISM 还是独立 Actor。

| 设置项 | 默认值 | 说明 |
|---|---:|---|
| `Render Mode` | `HISM` | 建筑运行时使用的渲染方式。 |

可用模式包括：

| 模式 | 说明 |
|---|---|
| `HISM` | 使用 HISM Instance 渲染，适合墙体、地基和屋顶等大量重复建筑。 |
| `Actor` | 生成独立 Actor，适合门、箱子、工作台等需要交互或自定义行为的建筑。 |

## Module

Module 设置仅在以下模式下使用：

```text
Render Mode = HISM
```

| 设置项 | 说明 |
|---|---|
| `Module Definition` | HISM 建筑使用的模块配置。 |

`Module Definition` 通常包含：

- Static Mesh
- 最终建筑碰撞配置
- 模块级配置
- HISM 创建所需数据

使用 HISM 模式时，必须配置有效的 `Module Definition`。

## Actor

Actor 设置仅在以下模式下使用：

```text
Render Mode = Actor
```

| 设置项 | 说明 |
|---|---|
| `Actor Class` | 建筑确认后生成的 Actor 类。 |

`Actor Class` 应继承插件提供的：

```text
Building Entity Actor
```

适合使用 Actor 模式的建筑包括：

- 门
- 箱子
- 工作台
- 可交互设备
- 包含复杂组件的建筑
- 需要独立逻辑的建筑

## Ghost

Ghost 设置用于配置建筑放置阶段使用的预览网格体。

| 设置项 | 默认值 | 说明 |
|---|---:|---|
| `Preview Mesh` | `None` | 建筑预览使用的 Static Mesh。 |
| `Override Ghost Collision Profile` | 关闭 | 是否覆盖项目默认的 Ghost Collision Profile。 |
| `Ghost Collision Profile Override` | 未配置 | 当前建筑单独使用的 Ghost Collision Profile。 |

### Preview Mesh

`Preview Mesh` 用于：

- 显示建筑预览
- 计算建筑范围
- 执行放置碰撞检测
- 搜索附近建筑
- 读取 Static Mesh Socket

对于 HISM 建筑，未配置 `Preview Mesh` 时，预览系统可以使用 `Module Definition` 中的 Mesh。

对于 Actor 模式建筑，建议始终配置一个能够代表建筑主要占地范围的 `Preview Mesh`。

### Ghost Collision Profile Override

默认情况下，建筑预览使用项目设置中的：

```text
Default Ghost Collision Profile
```

启用：

```text
Override Ghost Collision Profile
```

后，可以为当前建筑指定独立的碰撞配置。

适合需要特殊放置规则的建筑，例如：

- 可以穿过角色的装饰物
- 使用不同碰撞范围的大型建筑
- 只允许在特定表面放置的建筑

碰撞配置请参阅 [碰撞配置](collision-profiles.md)。

## Placement

放置设置用于控制建筑分类、网格移动和基础放置要求。

| 设置项 | 默认值 | 说明 |
|---|---:|---|
| `Category` | `None` | 建筑在建造菜单中的逻辑分类。 |
| `Grid Size` | `100 cm` | 网格移动或位置调整使用的步长。 |
| `Requires Foundation` | 关闭 | 当前建筑是否要求有效的地基支撑。 |

### Category

`Category` 用于在建造菜单中对建筑进行分组。

例如：

```text
Foundation
Wall
Floor
Roof
Decoration
Furniture
Production
```

该分类只用于建筑列表和 UI 组织，不属于吸附分组。

### Grid Size

`Grid Size` 表示建筑进行网格移动时使用的距离步长。

默认值：

```text
100 cm
```

不使用网格放置的项目可以忽略该值，或根据自己的放置逻辑使用。

### Requires Foundation

启用后，当前建筑在放置时需要满足地基支撑要求。

支撑判断通过碰撞查询完成，不依赖 Socket 吸附。

结构支撑的详细说明请参阅 [结构支撑与坍塌](../building-system/structural-support.md)。

## Unlock

解锁设置用于控制建筑进入建造列表所需的条件。

| 设置项 | 默认值 | 说明 |
|---|---:|---|
| `Required Architect Level` | `1` | 解锁当前建筑需要的最低建筑等级。 |

插件或项目 UI 可以根据该值决定建筑是否：

- 显示
- 锁定
- 允许选择
- 允许建造

具体等级数据由项目自己的角色或进度系统提供。

## Cost

成本设置用于配置建筑所需的资源。

| 设置项 | 默认值 | 说明 |
|---|---:|---|
| `Resource Cost` | 空 | 简单的资源名称与数量映射。 |
| `Cost Set` | `None` | 可扩展的建筑成本配置。 |

### Resource Cost

`Resource Cost` 是简单的资源数量配置。

例如：

| Resource | Amount |
|---|---:|
| `Wood` | `20` |
| `Stone` | `10` |

适合：

- 在 UI 中快速显示资源成本
- 简单项目直接读取
- 不需要复杂成本逻辑的项目

### Cost Set

`Cost Set` 用于完整的成本检查和资源消耗。

它支持通过不同的 Evaluator 接入：

- 背包物品
- 金币
- 角色属性
- 基地仓库
- 自定义资源系统

使用完整成本系统时，建议以 `Cost Set` 作为实际检查和消耗依据。

避免让 `Resource Cost` 和 `Cost Set` 配置不同的成本内容。

详细说明请参阅 [建筑成本系统](../building-system/cost-system.md)。

## Effects

特效设置用于控制当前建筑如何使用项目默认特效和建筑专属特效。

| 设置项 | 默认值 | 说明 |
|---|---:|---|
| `Effect Resolve Mode` | `Override Project Default` | 决定项目默认特效与建筑专属特效的组合方式。 |
| `Effect Set Override` | `None` | 当前建筑使用的专属 Effect Set。 |

### Effect Resolve Mode

| 模式 | 说明 |
|---|---|
| `Use Project Default` | 只使用项目设置中的默认 Effect Set。 |
| `Override Project Default` | 使用当前建筑的 Effect Set 替换项目默认配置。 |
| `Play Default Then Override` | 先播放项目默认特效，再播放当前建筑的专属特效。 |
| `Disabled` | 当前建筑不播放建筑特效。 |

`Effect Set Override` 仅在需要使用建筑专属特效时显示。

建筑特效的详细说明请参阅 [建筑特效](../building-system/building-effects.md)。

## Entity

Entity 设置用于配置建筑创建时写入实体的初始 Gameplay Tags 和属性。

| 设置项 | 说明 |
|---|---|
| `Initial Entity Data` | 新建筑创建时使用的初始实体数据。 |

`Initial Entity Data` 包含：

| 字段 | 说明 |
|---|---|
| `Tags` | 建筑创建时拥有的 Gameplay Tags。 |
| `Attributes` | 建筑创建时拥有的数值属性。 |

### Tags

`Tags` 用于标识建筑的玩法特征。

例如：

```text
Building.Type.Foundation
Building.Type.Wall
Building.Material.Wood
Building.Function.Storage
```

这些 Gameplay Tags 可以用于：

- 建筑筛选
- 交互判断
- 伤害规则
- 存档数据
- 项目自定义玩法逻辑

### Attributes

每个建筑属性包含：

| 字段 | 说明 |
|---|---|
| `Attribute Tag` | 属性使用的 Gameplay Tag。 |
| `Value` | 建筑创建时的初始数值。 |

例如：

| Attribute Tag | Value |
|---|---:|
| `Building.Attr.Health` | `100` |
| `Building.Attr.Durability` | `50` |
| `Building.Attr.Level` | `1` |

属性值会在建筑实体创建时写入。

## HISM 建筑配置示例

一个普通墙体可以使用以下配置：

| 设置项 | 示例值 |
|---|---|
| `Display Name` | 木制墙体 |
| `Render Mode` | `HISM` |
| `Module Definition` | `DA_Module_Wall_Wood` |
| `Preview Mesh` | `SM_Wall_Wood` |
| `Category` | `Wall` |
| `Grid Size` | `100` |
| `Requires Foundation` | 启用 |
| `Cost Set` | `DA_Cost_Wall_Wood` |
| `Effect Resolve Mode` | `Use Project Default` |

## Actor 建筑配置示例

一个可交互工作台可以使用以下配置：

| 设置项 | 示例值 |
|---|---|
| `Display Name` | 工作台 |
| `Render Mode` | `Actor` |
| `Actor Class` | `BP_Building_Workbench` |
| `Preview Mesh` | `SM_Workbench` |
| `Category` | `Production` |
| `Requires Foundation` | 启用 |
| `Cost Set` | `DA_Cost_Workbench` |
| `Effect Resolve Mode` | `Override Project Default` |
| `Effect Set Override` | `DA_Effect_Workbench` |

## 配置检查

完成一个 `Building Data Asset` 后，建议检查：

| 问题 | 检查内容 |
|---|---|
| 建筑没有出现在列表中 | 检查 `Category`、UI 数据来源和资产是否已加载。 |
| HISM 建筑无法生成 | 检查 `Render Mode` 和 `Module Definition`。 |
| Actor 建筑无法生成 | 检查 `Actor Class` 是否有效。 |
| 没有建筑预览 | 检查 `Preview Mesh` 或 Module Mesh。 |
| Ghost 碰撞异常 | 检查 Ghost Collision Profile。 |
| 建筑没有成本 | 检查 `Resource Cost` 或 `Cost Set`。 |
| 建筑没有特效 | 检查 `Effect Resolve Mode` 和 Effect Set。 |
| 初始 Tag 或属性缺失 | 检查 `Initial Entity Data`。 |