# Building Data Asset

A `Building Data Asset` defines the complete configuration of a buildable object, including its UI information, rendering mode, preview mesh, placement rules, costs, effects, and initial Entity data.

Each building type usually has its own `Building Data Asset`.

For example:

```text
DA_Foundation_Wood
DA_Wall_Wood
DA_Roof_Wood
DA_Workbench
```

## Creating a Building Data Asset

In the Content Browser, open:

```text
Add → Miscellaneous → Data Asset
```

Select:

```text
Building Data Asset
```

After creating the asset, configure its building data in the Details panel.

## UI

The UI settings control how the building is displayed in the building menu.

| Setting | Description |
|---|---|
| `Sort Index` | Determines the building's order in the building menu. |
| `Display Name` | The localized name displayed in the UI. |
| `Icon` | The icon displayed in the building menu. |

### Sort Index

`Sort Index` controls the display order of buildings within the same category.

Buildings with lower values are generally displayed first.

For example:

| Building | Sort Index |
|---|---:|
| Wooden Foundation | `0` |
| Wooden Wall | `10` |
| Wooden Roof | `20` |

## Rendering

The rendering settings determine whether the building uses HISM or an independent Actor at runtime.

| Setting | Default | Description |
|---|---:|---|
| `Render Mode` | `HISM` | The rendering mode used by the building at runtime. |

Available modes include:

| Mode | Description |
|---|---|
| `HISM` | Uses an HISM Instance for rendering. Suitable for large numbers of repeated buildings such as walls, foundations, and roofs. |
| `Actor` | Spawns an independent Actor. Suitable for buildings such as doors, containers, and workbenches that require interaction or custom behavior. |

## Module

The Module settings are used only when:

```text
Render Mode = HISM
```

| Setting | Description |
|---|---|
| `Module Definition` | The module configuration used by the HISM building. |

`Module Definition` usually contains:

- Static Mesh
- Final building collision configuration
- Module-level settings
- Data required to create the HISM

A valid `Module Definition` must be configured when using HISM mode.

## Actor

The Actor settings are used only when:

```text
Render Mode = Actor
```

| Setting | Description |
|---|---|
| `Actor Class` | The Actor class spawned after the building is confirmed. |

`Actor Class` should inherit from the plugin-provided:

```text
Building Entity Actor
```

Buildings suitable for Actor mode include:

- Doors
- Containers
- Workbenches
- Interactive devices
- Buildings with complex components
- Buildings that require independent logic

## Ghost

The Ghost settings configure the preview mesh used during building placement.

| Setting | Default | Description |
|---|---:|---|
| `Preview Mesh` | `None` | The Static Mesh used by the building preview. |
| `Override Ghost Collision Profile` | Disabled | Determines whether to override the project's default Ghost Collision Profile. |
| `Ghost Collision Profile Override` | Not configured | The Ghost Collision Profile used specifically by this building. |

### Preview Mesh

`Preview Mesh` is used to:

- Display the building preview
- Calculate building bounds
- Perform placement collision checks
- Search for nearby buildings
- Read Static Mesh Sockets

For HISM buildings, if `Preview Mesh` is not configured, the preview system can use the Mesh from `Module Definition`.

For Actor-mode buildings, it is recommended to always configure a `Preview Mesh` that represents the building's primary occupied area.

### Ghost Collision Profile Override

By default, building previews use the following project setting:

```text
Default Ghost Collision Profile
```

After enabling:

```text
Override Ghost Collision Profile
```

you can assign a separate collision profile to the current building.

This is useful for buildings with special placement rules, such as:

- Decorations that can overlap characters
- Large buildings that use a different collision area
- Buildings that can only be placed on specific surfaces

For collision configuration, see [Collision Configuration](collision-profiles.md).

## Placement

The placement settings control the building category, grid movement, and basic placement requirements.

| Setting | Default | Description |
|---|---:|---|
| `Category` | `None` | The building's logical category in the building menu. |
| `Grid Size` | `100 cm` | The step size used for grid movement or position adjustments. |
| `Requires Foundation` | Disabled | Determines whether the building requires valid foundation support. |

### Category

`Category` is used to group buildings in the building menu.

For example:

```text
Foundation
Wall
Floor
Roof
Decoration
Furniture
Production
```

This category is used only for building lists and UI organization. It is not a Snap Group.

### Grid Size

`Grid Size` specifies the distance step used when moving a building on a grid.

Default value:

```text
100 cm
```

Projects that do not use grid-based placement can ignore this value or use it in their own placement logic.

### Requires Foundation

When enabled, the building must satisfy the foundation support requirements before it can be placed.

Support validation is performed through collision queries and does not depend on Socket snapping.

For more information, see [Structural Support and Collapse](../building-system/structural-support.md).

## Unlock

The unlock settings define the requirements for adding the building to the available building list.

| Setting | Default | Description |
|---|---:|---|
| `Required Architect Level` | `1` | The minimum building level required to unlock this building. |

The plugin or project UI can use this value to determine whether the building is:

- Displayed
- Locked
- Selectable
- Buildable

The actual level data must be provided by the project's own character or progression system.

## Cost

The cost settings configure the resources required to construct the building.

| Setting | Default | Description |
|---|---:|---|
| `Resource Cost` | Empty | A simple mapping between resource names and quantities. |
| `Cost Set` | `None` | An extensible building cost configuration. |

### Resource Cost

`Resource Cost` provides a simple resource quantity configuration.

For example:

| Resource | Amount |
|---|---:|
| `Wood` | `20` |
| `Stone` | `10` |

It is suitable for:

- Quickly displaying resource costs in the UI
- Direct use in simple projects
- Projects that do not require complex cost logic

### Cost Set

`Cost Set` is used for complete cost validation and resource consumption.

It supports different Evaluators for integrating:

- Inventory items
- Currency
- Character attributes
- Base storage
- Custom resource systems

When using the complete cost system, it is recommended to use `Cost Set` as the actual source for validation and resource consumption.

Avoid configuring different costs in `Resource Cost` and `Cost Set`.

For more information, see [Building Cost System](../building-system/cost-system.md).

## Effects

The effect settings determine how the current building uses project-default effects and building-specific effects.

| Setting | Default | Description |
|---|---:|---|
| `Effect Resolve Mode` | `Override Project Default` | Determines how the project-default Effect Set and building-specific Effect Set are combined. |
| `Effect Set Override` | `None` | The building-specific Effect Set used by this building. |

### Effect Resolve Mode

| Mode | Description |
|---|---|
| `Use Project Default` | Uses only the default Effect Set configured in the project settings. |
| `Override Project Default` | Replaces the project-default configuration with the current building's Effect Set. |
| `Play Default Then Override` | Plays the project-default effects first, followed by the building-specific effects. |
| `Disabled` | Disables building effects for the current building. |

`Effect Set Override` is displayed only when a building-specific Effect Set is required.

For more information, see [Building Effects](../building-system/building-effects.md).

## Entity

The Entity settings configure the initial Gameplay Tags and attributes written to the Entity when the building is created.

| Setting | Description |
|---|---|
| `Initial Entity Data` | The initial Entity data used when a new building is created. |

`Initial Entity Data` contains:

| Field | Description |
|---|---|
| `Tags` | Gameplay Tags assigned when the building is created. |
| `Attributes` | Numeric attributes assigned when the building is created. |

### Tags

`Tags` identify the gameplay characteristics of a building.

For example:

```text
Building.Type.Foundation
Building.Type.Wall
Building.Material.Wood
Building.Function.Storage
```

These Gameplay Tags can be used for:

- Building filtering
- Interaction checks
- Damage rules
- Save data
- Project-specific gameplay logic

### Attributes

Each building attribute contains:

| Field | Description |
|---|---|
| `Attribute Tag` | The Gameplay Tag used to identify the attribute. |
| `Value` | The initial value assigned when the building is created. |

For example:

| Attribute Tag | Value |
|---|---:|
| `Building.Attr.Health` | `100` |
| `Building.Attr.Durability` | `50` |
| `Building.Attr.Level` | `1` |

Attribute values are written when the Building Entity is created.

## HISM Building Configuration Example

A standard wall can use the following configuration:

| Setting | Example Value |
|---|---|
| `Display Name` | Wooden Wall |
| `Render Mode` | `HISM` |
| `Module Definition` | `DA_Module_Wall_Wood` |
| `Preview Mesh` | `SM_Wall_Wood` |
| `Category` | `Wall` |
| `Grid Size` | `100` |
| `Requires Foundation` | Enabled |
| `Cost Set` | `DA_Cost_Wall_Wood` |
| `Effect Resolve Mode` | `Use Project Default` |

## Actor Building Configuration Example

An interactive workbench can use the following configuration:

| Setting | Example Value |
|---|---|
| `Display Name` | Workbench |
| `Render Mode` | `Actor` |
| `Actor Class` | `BP_Building_Workbench` |
| `Preview Mesh` | `SM_Workbench` |
| `Category` | `Production` |
| `Requires Foundation` | Enabled |
| `Cost Set` | `DA_Cost_Workbench` |
| `Effect Resolve Mode` | `Override Project Default` |
| `Effect Set Override` | `DA_Effect_Workbench` |

## Configuration Checklist

After configuring a `Building Data Asset`, check the following:

| Issue | What to Check |
|---|---|
| The building does not appear in the list | Check `Category`, the UI data source, and whether the asset has been loaded. |
| The HISM building cannot be created | Check `Render Mode` and `Module Definition`. |
| The Actor building cannot be created | Check whether `Actor Class` is valid. |
| No building preview is displayed | Check `Preview Mesh` or the Module Mesh. |
| Ghost collision behaves incorrectly | Check the Ghost Collision Profile. |
| The building has no cost | Check `Resource Cost` or `Cost Set`. |
| The building has no effects | Check `Effect Resolve Mode` and the Effect Set. |
| Initial Tags or attributes are missing | Check `Initial Entity Data`. |