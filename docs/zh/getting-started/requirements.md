# 环境要求

在安装插件前，请确认项目满足以下条件。

## Unreal Engine

* 当前支持版本：**Unreal Engine 5.4-5.8**
* 建议使用与插件发布版本一致的引擎版本
* 其他引擎版本的兼容情况请以 Fab 商品页面或版本记录为准

不建议直接将插件复制到未明确支持的引擎版本中使用，因为 Unreal Engine 不同版本之间可能存在 C++ API 和序列化格式差异。

## 项目类型

插件可以用于：

* 纯蓝图项目
* C++ 项目
* 单人项目
* Listen Server 多人项目

标准的建筑配置和使用流程可以通过蓝图完成。

只有在修改插件源码或进行底层 C++ 扩展时，才需要将项目配置为 C++ 项目。

## 开发环境

### 纯蓝图项目

正常使用插件时，不需要安装 Visual Studio，也不需要在项目中创建 C++ 类。

用户可以通过以下内容配置和使用插件：

* Blueprint Components
* Data Assets
* Blueprint Events
* Blueprint Interfaces
* Project Settings

### C++ 项目

需要修改或扩展插件 C++ 代码时，建议使用：

* Visual Studio 2022
* 对应 Unreal Engine 版本要求的 C++ 工具链
* Windows 10 或 Windows 11 SDK

具体编译环境应与所使用的 Unreal Engine 版本要求保持一致。

## 插件依赖

插件内部使用了部分 Unreal Engine 内置模块，例如：

* Gameplay Tags
* Niagara
* Networking
* Hierarchical Instanced Static Mesh

5.4 需要StructUtils
这些依赖会由插件模块自动加载，正常安装时不需要手动修改项目的 `Build.cs`。

项目仍需要根据实际功能配置：

* Collision Channels
* Collision Profiles
* Gameplay Tags
* 建筑系统相关插件设置

详细步骤请参考[项目配置](../project-setup/plugin-settings.md)。

## 网络环境

多人功能需要项目正确配置 Unreal Engine 网络框架。

当前文档主要以以下模式为例：

* Standalone
* Listen Server
* 多客户端 PIE 测试

客户端负责建筑预览和请求提交，正式的建筑创建、移动和删除由服务器验证并执行。

## 平台说明

插件当前主要在 Windows 开发环境中进行测试。

其他目标平台是否可用，还需要结合目标平台对以下功能的支持进行验证：

* Unreal Engine C++ 插件
* HISM 渲染
* 网络复制
* Niagara
* 项目使用的自定义输入和 UI 系统

在发布到新的目标平台前，建议完成完整的编辑器测试和打包测试。
