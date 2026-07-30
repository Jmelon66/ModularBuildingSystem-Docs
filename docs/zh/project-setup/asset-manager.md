<!--
 * @Author: ZhiYing Li 961255554@qq.com
 * @Date: 2026-07-17 15:19:49
 * @LastEditors: Melon66 961255554@qq.com
 * @LastEditTime: 2026-07-30 14:29:20
 * @FilePath: \RecoveredDocs\Documentation\docs\zh\project-setup\asset-manager.md
 * @Description: 
-->
# 配置资产管理器

插件通过 Unreal Engine 的 `Asset Manager` 扫描并加载建筑数据资产。首次使用时，需要将 `BuildingDataAsset` 注册为可扫描的主资产类型。

打开：

`Edit` → `Project Settings` → `Game` → `Asset Manager`

在 `Primary Asset Types to Scan` 中添加一个新条目，并按以下方式配置：

| 配置项 | 值 |
|---|---|
| `Primary Asset Type` | `BuildingDataAsset` |
| `Asset Base Class` | `BuildingDataAsset` |
| `Has Blueprint Classes` | 关闭 |
| `Is Editor Only` | 关闭 |
| `Directories` | 建筑数据资产所在目录 |
| `Apply Recursively` | true |
| `Cook Rule` | `Always Cook` |

例如，建筑数据资产统一存放在：

```text
/Game/BuildingAssets
```

![配置 BuildingDataAsset 资产扫描](../../assets/images/project-setup/configure-building-asset-manager.png)
