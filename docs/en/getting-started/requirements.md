# Requirements

Before installing the plugin, make sure that your project meets the following requirements.

## Unreal Engine

* Currently supported version: **Unreal Engine 5.4-5.8**
* It is recommended to use the same engine version as the plugin release.
* For compatibility with other engine versions, refer to the Fab product page or the plugin changelog.

Copying the plugin directly into an unsupported engine version is not recommended, because Unreal Engine versions may differ in their C++ APIs and serialization formats.

## Project Types

The plugin can be used in:

* Blueprint-only projects
* C++ projects
* Single-player projects
* Listen Server multiplayer projects

Standard building configuration and workflows can be completed entirely in Blueprints.

A C++ project is required only when modifying the plugin source code or implementing low-level C++ extensions.

## Development Environment

### Blueprint-Only Projects

For standard plugin usage, Visual Studio is not required, and you do not need to create any C++ classes in the project.

The plugin can be configured and used through:

* Blueprint Components
* Data Assets
* Blueprint Events
* Blueprint Interfaces
* Project Settings

### C++ Projects

When modifying or extending the plugin's C++ code, the following environment is recommended:

* Visual Studio 2022
* The C++ toolchain required by the corresponding Unreal Engine version
* Windows 10 or Windows 11 SDK

The build environment should match the requirements of the Unreal Engine version being used.

## Plugin Dependencies

The plugin uses several built-in Unreal Engine modules, including:

* Gameplay Tags
* Niagara
* Networking
* Hierarchical Instanced Static Mesh

These dependencies are loaded automatically by the plugin modules. Under normal installation conditions, the project's `Build.cs` file does not need to be modified manually.

The project still needs to configure the following according to its requirements:

* Collision Channels
* Collision Profiles
* Gameplay Tags
* Building system plugin settings

For detailed steps, see [Project Settings](../project-setup/plugin-settings.md).

## Network Environment

Multiplayer functionality requires the project's Unreal Engine networking framework to be configured correctly.

The current documentation primarily covers the following modes:

* Standalone
* Listen Server
* Multi-client PIE testing

Clients handle building previews and request submission. Final building creation, movement, and removal are validated and executed by the server.

## Platform Notes

The plugin is currently tested primarily in Windows development environments.

Support for other target platforms must be verified based on their compatibility with:

* Unreal Engine C++ plugins
* HISM rendering
* Network replication
* Niagara
* The project's custom input and UI systems

Before releasing on a new target platform, complete both editor testing and packaged build testing.