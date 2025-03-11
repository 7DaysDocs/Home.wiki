# **Custom Blocks Guide for blocks.xml**  

## **Usage**  
To add a custom block in *blocks.xml*, use the following format:  

### **Example blocks.xml (for a modlet)**
```xml
<append xpath="/blocks">
    <!-- Add custom blocks here -->
</append>
```
Each block is defined as:  
```xml
<block name="{BLOCK_NAME}">
    <property name="{PROPERTY_NAME}" value="{PROPERTY_VALUE}"/>
    <!-- Add additional values here -->
</block>
```
<append xpath="/blocks">
    <!-- Add custom blocks here --!>
</append>


Each block is defined as:  

xml
<block name="{BLOCK_NAME}">
    <property name="{PROPERTY_NAME}" value="{PROPERTY_VALUE}"/>
    <!-- Add additional values here --!>
</block>



---

## **{PROPERTY_NAME} Property Names**  

### **General Properties**  
- `Extends` – Inherits properties from another block definition.  
- `Class` – Defines how the block behaves (see full list below).  
- `DescriptionKey` – Links to localization text for in-game descriptions.  
- `Group` – Determines where the block appears in the creative menu.  
- `FilterTags` – Assigns block to categories used for searching in the creative menu.  
- `Shape` – Defines collision and rendering behavior (e.g., `cube`, `New`).  
- `Model` – Specifies the 3D model used for rendering (e.g., `cube`).  
- `SortOrder1` – Primary sorting order in the creative menu (hex).  
- `SortOrder2` – Secondary sorting order (hex).  
- `Material` – Defines material properties like sound, destruction effects, etc.  
- `LightOpacity` – Controls light passing through (0 = transparent, 255 = fully opaque).  
- `ImposterExchange` – Sets the LOD (Level of Detail) model used for distant rendering.  

### **Structural & Physics Properties**  
- `Path` – Defines how AI and physics interact with the block (`solid`, `walkable`, etc.).  
- `Mass` – Affects physics behavior when block falls (`float` values).  
- `Density` – Affects how much force is needed to break the block.  
- `MaxDamage` – Defines block durability.  
- `Collide` – Determines collision behavior (`true`/`false`).  
- `ShowModelOnFall` – Whether the model remains visible when it becomes a "falling entity".  

### **Interaction & Gameplay Properties**  
- `TriggerDelay` – Delay before triggering an event (used for traps).  
- `TriggerSound` – Sound played when block is activated.  
- `DestroyFX` – Defines destruction particle effects.  
- `Explosion` – If present, the block explodes on destruction.  
- `BlockParticle` – Controls particle effects when block is hit.  
- `DropItem` – Determines if block drops an item when broken.  
- `DropEvent` – Special event triggered when the block falls (`Fall`, `Destroy`, etc.).  

### **Electrical & Animation Properties**  
- `PowerRequired` – Amount of power needed for operation.  
- `PoweredTrigger` – What event triggers the powered state.  
- `Animation` – Defines animations for doors, hatches, etc.  
- `SoundOpen` – Sound played when block is opened.  
- `SoundClose` – Sound played when block is closed.  

---


# **Advanced *blocks.xml* Properties Reference**  

These properties are used for **fine-tuning** block behavior, adjusting **visuals**, **collisions**, **icons**, **tooltips**, and **UI display properties**.

---

## **{PROPERTY_NAME} Advanced Property Names**  

### **Visual & Mesh Adjustments**  
- `Offset` – Adjusts the block’s position in the world (x, y, z).  
- `Rotation` – Defines default rotation (typically 0,0,0 but can be adjusted).  
- `Scale` – Changes block size (x, y, z scale factors).  
- `Mesh` – Defines the 3D model used (resources/models/{mesh}.mesh).  
- `MaterialTexture` – Assigns a texture override.  
- `ImposterTexture` – Defines low-res LOD (Level of Detail) textures for distance rendering.  
- `CollisionShape` – Custom collision box definition.  
- `UVScroll` – Creates animated textures by scrolling UV maps.  

### **UI & Tooltips**  
- `DisplayType` – Determines how block properties appear in UI (Standard, Special, None).  
- `Icon` – Custom icon image for the block in menus (UIAtlas or path reference).  
- `DescriptionKey` – Links to localization for block descriptions.  
- `BlockCategoryIcon` – Displays small UI icons (hazards, offsets, etc.).  
- `CustomInfo` – Allows additional information to be displayed in UI.  

### **Gameplay & Interaction**  
- `IsNavigable` – AI pathing rule (true/false).  
- `UseTime` – Time (in seconds) required to use/interact with the block.  
- `BreakSound` – Sound when the block is destroyed.  
- `ImpactEffect` – Defines particle effect when hit.  
- `Harvestable` – Determines if block can be harvested (true/false).  
- `PickupItem` – Allows the block to be picked up (true/false, or item name).  
- `BiomeOverride` – Changes block behavior depending on biome.  

### **Electrical & Automation**  
- `WireConnection` – Defines how electrical wires attach to the block.  
- `PoweredAnimation` – Ties animations to power state (Open, Close, Idle).  
- `PowerRange` – Distance electrical power can travel.  
- `TriggerRadius` – Radius for trap activation (e.g., pressure plates, sensors).  
- `TriggerDelay` – Delay before the block activates (traps, pressure plates).  

---

## **{PROPERTY_VALUE} Property Values**  

### **General**  
| Property       | Type      | Example Values |
|---------------|----------|---------------|
| Group       | string  | Building, Decor, Lights, Traps |
| FilterTags  | string  | MC_building, SC_traps, MC_decor |
| Shape       | string  | cube, New, Ramp, Pole, HalfBlock |
| Model       | string  | cube, ramp, pillar, custommodelname |
| SortOrder1  | hex     | B754, A100, C200 (Determines creative menu sorting) |
| SortOrder2  | hex     | 0200, 0300, 0010 (Sub-sorting order) |

### **Structural & Physics**  
| Property       | Type      | Example Values |
|---------------|----------|---------------|
| Path        | string  | solid, walkable, no_path |
| Mass        | float   | 1.0, 5.5, 10.0 |
| Density     | float   | 0.5, 1.0, 3.0 |
| MaxDamage   | integer | 500, 1000, 2000 |
| Collide     | boolean | true, false |
| ShowModelOnFall | boolean | true, false |

### **Interaction & Gameplay**  
| Property       | Type      | Example Values |
|---------------|----------|---------------|
| TriggerDelay | float  | 0.25, 1.0, 2.5 |
| TriggerSound | string | trapConcTrigger, metalTrigger, woodTrigger |
| DestroyFX    | string | blockdestroy_stone, trapConcDestroy, woodDestroy |
| Explosion    | string | smallExplosion, largeExplosion |
| DropItem     | boolean | true, false |
| DropEvent    | string | Fall, Destroy, None |

### **Electrical & Animation**  
| Property       | Type      | Example Values |
|---------------|----------|---------------|
| PowerRequired | integer | 5, 10, 15 |
| PoweredTrigger | string | On, Off, MotionSensor |
| Animation     | string | Open, Close, Idle |
| SoundOpen     | string | hatchOpen, metalDoorOpen |
| SoundClose    | string | hatchClose, woodDoorClose |

---

## **SortOrder Explanation**
- Blocks are sorted **first** by SortOrder1 (Primary Category).  
- Within that, they are sorted by SortOrder2 (Sub-category).  
- The values are hexadecimal (0-9, A-F).  
- **Lower values appear first in the creative menu.**  

#### **Example Sorting:**
| Block Name | SortOrder1 | SortOrder2 | Appears in Menu as |
|------------|-----------|-----------|------------------|
| concreteBlock | A000 | 0000 | First in concrete |
| concreteTrap | A100 | 0000 | After regular concrete |
| reinforcedConcrete | A200 | 0000 | After traps |
| steelBlock | B000 | 0000 | After concrete |

---

## **{PROPERTY_VALUE} Advanced Property Values**  

### **Visual & Mesh**  
| Property | Type | Example Values | Description |
|----------|------|---------------|-------------|
| Offset | vector3 | 0,0,0, 1.5,0,-0.5 | Adjusts model position relative to block space. |
| Rotation | vector3 | 0,0,0, 90,0,180 | Sets default rotation. |
| Scale | vector3 | 1,1,1, 0.5,1,2 | Scales model. |
| Mesh | string | resources/models/block_trap.mesh | Changes the 3D model. |
| MaterialTexture | string | concrete, wood_planks | Overrides texture. |
| ImposterTexture | string | imposter_concrete | Sets lower-quality LOD texture. |
| CollisionShape | string | box, custom_shape_1 | Defines a custom hitbox. |
| UVScroll | float | 0.1, 0.2 | Scrolls UV texture for animation. |

### **UI & Tooltips**  
| Property | Type | Example Values | Description |
|----------|------|---------------|-------------|
| DisplayType | string | Standard, Special, None | Determines UI display. |
| Icon | string | UIAtlas/icon_trap, custom_icon.png | Assigns an inventory icon. |
| DescriptionKey | string | customTrapDesc | Localization key for descriptions. |
| BlockCategoryIcon | string | hazard, offset | Displays a UI icon. |
| CustomInfo | string | flammable, fragile | Adds extra UI info. |

### **Gameplay & Interaction**  
| Property | Type | Example Values | Description |
|----------|------|---------------|-------------|
| IsNavigable | boolean | true, false | AI pathing (walkable or not). |
| UseTime | float | 1.0, 2.5 | Time required to interact. |
| BreakSound | string | stoneBreak, metalBreak | Sound when destroyed. |
| ImpactEffect | string | stoneImpact, woodImpact | Particle effect on hit. |
| Harvestable | boolean | true, false | Can be harvested. |
| PickupItem | string/boolean | true, trap_block_item | Can be picked up. |
| BiomeOverride | string | desert, wasteland | Alters behavior in biomes. |

### **Electrical & Automation**  
| Property | Type | Example Values | Description |
|----------|------|---------------|-------------|
| WireConnection | string | top, side, none | Defines where wires connect. |
| PoweredAnimation | string | On, Off, Idle | Animates with power. |
| PowerRange | integer | 5, 10, 15 | Distance power can travel. |
| TriggerRadius | float | 1.5, 3.0 | Activation radius for traps. |
| TriggerDelay | float | 0.5, 1.0 | Delay before triggering. |

---

## **Special Use Cases & Tips**  

### **1. Adding a Description to a Custom Block**  
1. Create an entry in *Localization.txt*:  
   

customTrapDesc,Custom Trap,This trap collapses when stepped on.


2. Add the reference in *blocks.xml*:  
   

```xml
   <property name="DescriptionKey" value="customTrapDesc"/>
```


### **2. Adding Hazard & Offset Icons in the UI**  
To display warning icons in the block menu:  

```xml
<property name="BlockCategoryIcon" value="hazard"/>
```

Other values:  
- hazard (dangerous)  
- offset (not center-aligned)  

### **3. Changing Block Position Without Changing Mesh**
If a block appears slightly misaligned, use Offset:  

```xml
<property name="Offset" value="0.5,0,0"/>
```

This moves the block **half a unit** along the X-axis.

### **4. Customizing Power Interaction**
To make a block power-activated, use:  

```xml
<property name="WireConnection" value="top"/>
<property name="PoweredAnimation" value="On"/>
```

This makes the block require **electrical wiring** to function.

### **5. Overriding Block Display in the UI**
To hide specific block info in the inventory menu:  

```xml
<property name="DisplayType" value="None"/>
```

This prevents properties from being displayed to players.

---


## **Complete List of Class Values**  
The **Class** property determines how the block behaves in the game.  

| Class Name           | Description |
|----------------------|-------------|
| `Block`             | Standard block with no special behavior. |
| `Loot`              | Used for loot containers like chests. |
| `SecureLoot`        | A secure loot container with a lock. |
| `TrapDoor`          | Functions as a trap door (e.g., hatches). |
| `Door`              | Standard door that can open and close. |
| `SecureDoor`        | A locked door that requires access. |
| `Trap`              | Generic trap block (e.g., spikes, blade traps). |
| `ElectricFence`     | Electric fence that deals damage. |
| `Turret`            | Auto-firing turret. |
| `Light`             | Emits light when powered or toggled. |
| `PoweredLight`      | A light source that requires power. |
| `Generator`         | Generates electricity when fueled. |
| `SolarPanel`        | Generates power from sunlight. |
| `BatteryBank`       | Stores and supplies electrical power. |
| `Switch`            | Toggle switch for power connections. |
| `PressurePlate`     | Activates when stepped on. |
| `MotionSensor`      | Detects movement and activates power. |
| `Camera`            | Surveillance camera that tracks movement. |
| `Workstation`       | Used for crafting (e.g., workbench, chemistry station). |
| `Furnace`           | Smelting station (e.g., forge). |
| `Campfire`          | Used for cooking food. |
| `Crop`              | Plant block that grows over time. |
| `Vehicle`           | Used for vehicle interactions. |
| `WaterSource`       | Provides water when interacted with. |
| `SolidBlock`        | A block that is fully solid (e.g., concrete, metal). |
| `Transparent`       | A block that is see-through (e.g., glass). |

---

## **{PROPERTY_VALUE} Property Values**  

### **General**  
| Property       | Type      | Example Values |
|---------------|----------|---------------|
| `Group`       | `string`  | `Building`, `Decor`, `Lights`, `Traps` |
| `FilterTags`  | `string`  | `MC_building`, `SC_traps`, `MC_decor` |
| `Shape`       | `string`  | `cube`, `New`, `Ramp`, `Pole`, `HalfBlock` |
| `Model`       | `string`  | `cube`, `ramp`, `pillar`, `custommodelname` |
| `SortOrder1`  | `hex`     | `B754`, `A100`, `C200` (Determines creative menu sorting) |
| `SortOrder2`  | `hex`     | `0200`, `0300`, `0010` (Sub-sorting order) |

### **Structural & Physics**  
| Property       | Type      | Example Values |
|---------------|----------|---------------|
| `Path`        | `string`  | `solid`, `walkable`, `no_path` |
| `Mass`        | `float`   | `1.0`, `5.5`, `10.0` |
| `Density`     | `float`   | `0.5`, `1.0`, `3.0` |
| `MaxDamage`   | `integer` | `500`, `1000`, `2000` |
| `Collide`     | `boolean` | `true`, `false` |
| `ShowModelOnFall` | `boolean` | `true`, `false` |

---

# **Ultimate Custom Blocks Guide for blocks.xml**  

## **Usage**  
To add a custom block in *blocks.xml*, use the following format:  

### **Example blocks.xml (for a modlet)**
```xml
<append xpath="/blocks">
    <!-- Add custom blocks here -->
</append>
```
Each block is defined as:  
```xml
<block name="{BLOCK_NAME}">
    <property name="{PROPERTY_NAME}" value="{PROPERTY_VALUE}"/>
    <!-- Additional properties go here -->
</block>
```

---

# **{PROPERTY_NAME} Property Names & Values**  

Below is a comprehensive list of **all known** block properties, categorized by function.  

---

## **📌 General Properties**  
| Property          | Type      | Example Values |
|------------------|----------|----------------|
| `Extends`        | `string`  | Name of the parent block to inherit from |
| `Class`          | `string`  | See **Complete List of Class Values** below |
| `DescriptionKey` | `string`  | Localization key (e.g., `blockDescriptionWoodFrame`) |
| `Group`         | `string`  | `Building`, `Decor`, `Traps`, `Lights`, `Workstations` |
| `FilterTags`    | `string`  | `MC_building`, `SC_traps`, `MC_decor` |
| `Shape`         | `string`  | `cube`, `New`, `Ramp`, `Pole`, `HalfBlock` |
| `Model`         | `string`  | `cube`, `ramp`, `pillar`, `custommodelname` |
| `SortOrder1`    | `hex`     | `B754`, `A100`, `C200` (Determines creative menu sorting) |
| `SortOrder2`    | `hex`     | `0200`, `0300`, `0010` (Sub-sorting order) |
| `Material`      | `string`  | `wood`, `stone`, `iron`, `concrete`, `steel` |
| `LightOpacity`  | `integer` | `0` (transparent) → `255` (fully opaque) |
| `ImposterExchange` | `string` | Sets the **LOD model** for distant rendering |

---

## **🛠️ Structural & Physics Properties**  
| Property        | Type      | Example Values |
|---------------|----------|----------------|
| `Path`        | `string`  | `solid`, `walkable`, `no_path`, `water` |
| `Mass`        | `float`   | `1.0`, `5.5`, `10.0` (Weight of block) |
| `Density`     | `float`   | `0.5`, `1.0`, `3.0` (How much force is needed to break it) |
| `MaxDamage`   | `integer` | `500`, `1000`, `2000` (Durability) |
| `Collide`     | `boolean` | `true`, `false` |
| `ShowModelOnFall` | `boolean` | `true`, `false` |

---

## **🔄 Interaction & Gameplay Properties**  
| Property        | Type      | Example Values |
|---------------|----------|----------------|
| `TriggerDelay` | `float`   | `0.5`, `1.0`, `5.0` (Seconds before triggering event) |
| `TriggerSound` | `string`  | Sound effect when activated |
| `DestroyFX`    | `string`  | Defines particle effects upon destruction |
| `Explosion`    | `boolean` | `true`, `false` |
| `BlockParticle` | `string` | Controls block hit particle effects |
| `DropItem`     | `string`  | Item that drops when destroyed |
| `DropEvent`    | `string`  | `Fall`, `Destroy`, `Break` (Triggers event when falling) |

---

## **⚡ Electrical & Animation Properties**  
| Property          | Type      | Example Values |
|------------------|----------|----------------|
| `PowerRequired`  | `float`   | `5.0`, `10.0`, `15.0` (Power usage) |
| `PoweredTrigger` | `string`  | `Switch`, `PressurePlate`, `MotionSensor` |
| `Animation`      | `string`  | `open`, `close`, `rotate`, `flicker` |
| `SoundOpen`      | `string`  | Sound effect when opening |
| `SoundClose`     | `string`  | Sound effect when closing |

---

# **📜 Complete List of Class Values**  
The **Class** property determines how the block behaves in the game.  

| Class Name           | Description |
|----------------------|-------------|
| `Block`             | Standard block with no special behavior. |
| `Loot`              | Used for loot containers like chests. |
| `SecureLoot`        | A secure loot container with a lock. |
| `TrapDoor`          | Functions as a trap door (e.g., hatches). |
| `Door`              | Standard door that can open and close. |
| `SecureDoor`        | A locked door that requires access. |
| `Trap`              | Generic trap block (e.g., spikes, blade traps). |
| `ElectricFence`     | Electric fence that deals damage. |
| `Turret`            | Auto-firing turret. |
| `Light`             | Emits light when powered or toggled. |
| `PoweredLight`      | A light source that requires power. |
| `Generator`         | Generates electricity when fueled. |
| `SolarPanel`        | Generates power from sunlight. |
| `BatteryBank`       | Stores and supplies electrical power. |
| `Switch`            | Toggle switch for power connections. |
| `PressurePlate`     | Activates when stepped on. |
| `MotionSensor`      | Detects movement and activates power. |
| `Camera`            | Surveillance camera that tracks movement. |
| `Workstation`       | Used for crafting (e.g., workbench, chemistry station). |
| `Furnace`           | Smelting station (e.g., forge). |
| `Campfire`          | Used for cooking food. |
| `Crop`              | Plant block that grows over time. |
| `Vehicle`           | Used for vehicle interactions. |
| `WaterSource`       | Provides water when interacted with. |
| `SolidBlock`        | A block that is fully solid (e.g., concrete, metal). |
| `Transparent`       | A block that is see-through (e.g., glass). |

---