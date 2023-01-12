# Creating Datapacks
Datapacks are designed to be flexible, modular extendable and easy.
To create your own datapack, simply open the datapacks folder, create a new folder named 'my-datapack'.
Congratulations! You've just made your own datapack.

#### Contents
1. [Datapack File](#datapack-file)
1. [Units](#units)
   1. [Commanders](#commanders)
   1. [Movement](#unit-movement)
   1. [Health](#unit-health)
   1. [Combat](#unit-combat)
1. [Tiles](#tiles)
   1. [Texturing](#tile-texturing)
   1. [Movement](#tile-movement)
   1. [Neighbours](#tile-neighbours)
1. Resources
1. [Mechanics](#mechanics)
   1. [Tags](#tags)
   1. [Attributes](#attributes)
   1. [Triggers](#triggers)
   1. [Abilities](#abilities)
   1. [Upgrades](#upgrades)
   1. [Selectors](#selectors)
   1. [Conditions](#conditions)
   1. [Actions](#actions)
1. [Advanced](#advanced)
   1. [Overriding](#object-overriding)
   1. [Extending](#object-extending)

## Datapack File
The datapack **optional** file allows you to add information to your datapack although currently only two keys have any effect. This file allows you to override the id for the datapack so that all the id's are not the same as the parent directory name, and also to create agnostic triggers which aren't connected to any unit or tile. This allows you to create a trigger which affects the world generally such as resetting all tiles to a specific state without being tied to a tile or unit existing.

 - `id`: Override the id of the folder given to create a new id for the datapack
 - `triggers`: [Triggers](#triggers)

> Example of a datapack file (my-datapack/datapack.json) which adds 10 health to all units
```json
{
  "id": "customname",
  "triggers": {
    "round": [{"modify": "units.health": "add": 10}]
  }
}
```

## Units
### Commanders
Each player must have one commander, if their commander dies or do not place one during setup, then they will be removed from the game. You can declare a unit at a commander by defining it in the unit's data file.

> Example of a commander unit's definition
```json
{
  "name": "I'm a commander",
  "commander": true
}
```

### Unit Movement
A unit has a range of movement which it may move per turn. Though this value may be altered via upgrades and other mechanics, it's initial range may be defined in it's datapack definition.

 - `range`: (Optional) The initial movement range of an entity (defaults to 2).
 - `notes`: (Optional) Has no effect.

**[Attributes](#attributes)**   
 Movement Range: `movement.range`  
 Remaining Movement: `movement.remaining` 
***

> Example of an entity with a high movement range
```json
{
  "name": "Cavalry",
  "movement": {
    "range": 4
  }
}
```
### Unit Health
A unit's health will regenerate slightly when it's player's turn begin up to it's defined maximum health.

 - `max`: (Optional) The unit's maximum health, defaults to 100
 - `notes`: (Optional) Has no effect.

**[Attributes](#attributes)**   
 Max Health `health.max`  
 Remaining Health: `health` (if 0 or less, the unit will be removed)  
***

> Example of unit health
```json
{
  "name": "Cavalry",
  "health": { 
    "max": 150,
    "regen": 10,
  }
}
```
### Unit Combat
A unit's combat may be modified in multiple ways which affect the range at which a unit may attack another, the damage damage dealt, the unit's defense and the rate to which the unit reloads. Note, attack and defense will be reduced based on if the unit has moved and the current % of health that unit has.

 - `range`: (Optional) The number of tiles to which a unit may attack another (defaults to 1).
 - `attack`: (Optional) The amount of damage a unit performs before penalties are applied (defaults to 20).
 - `defense`: (Optional) The amount of damage reduced during combat before penalties are applied (defaults to 10).
 - `reload`: (Optional) The number of additional turns between attacks (defaults to 0).
 - `notes`: (Optional) Has no effect.

**[Attributes](#attributes)**   
 Combat Range `combat.range`  
 Combat Attack: `combat.attack`  
 Combat Defense: `combat.defense`  
 Combat Reload: `combat.reload`  
 Combat Cooldown: `combat.cooldown` (used to count remaining turns until `can-attack` is re-enabled. Once the unit attacks, this should reset to the `combat.reload`)  
 Combat Can Attack: `combat.can-attack` (if true, can attack. This value is automatically set to false when the unit attacks another unit)  
***

> Example of unit combat
```json
{
  "name": "Cannons",
  "combat": { 
    "range": 5,
    "attack": 50,
    "defense": 0,
    "reload": 4
  }
}
```


## Tiles
### Tile Texturing
Tile texturing is fairly straight forward but allows for a lot of variation. 
Tiles will be assigned a color and optional image during the map generation chosen based on a tile's configuration. 
Both the color and image data resides in the `textures` key in the tile dictionary.
This object may have the following sub-keys:
 - `color`: A string, list of strings or probability map denoting a hex color. 
 - `image`: An optional string, list of strings or probability map denoting an image resource which will overlay the tile.
Note, images can degrade performance so you should limit the use of images. Not using an image tag will not render an image. Including a `null` option in the list will result in the change for a tile to not use an image; meaning a tile will have a change of rendering a texture or not to help improve variation whilst reducing the hit to performance. In a probability map, you may use the key `"null"` which will have the same effect.

**[Attributes](#attributes)**   
 Tile color `texture.color`  
 Tile background: `combat.background`   
***
 
> Example of a single color option
```json
{
  "name": "Sand",
  "textures": {
    "color": "#ccc572"
  }
} 
```
> Example of list of colors (one will be chosen at random during map generation).
```json
{
  "name": "Sand",
  "textures": {
    "color": ["#ccc572", "#c0c572", "#cfc572"]
  }
}
```
> Example of a probability map, higher values denote higher probabilities.
```json
{
  "name": "Sand",
  "textures": {
    "color": {
      "#ccc572": 3, 
      "#c0c572": 1, 
      "#cfc572": 1
    }
  }
}
```
> Example of a single image overlay
```json
{
  "name": "Sand",
  "textures": {
    "color": "#ccc572",
    "image": "my-datapack:tiles.sand.png"
  }
} 
```
> Example of list of colors (one will be chosen at random during map generation).
```json
{
  "name": "Sand",
  "textures": {
    "color": "#ccc572",
    "image": [null, "my-datapack:tiles.sand1.png", "my-datapack:tiles.sand2.png"],
    "note": "Null used to allow just the color to be rendered for performance"
  }
}
```
> Example of a probability map, higher values denote higher probabilities.
```json
{
  "name": "Sand",
  "textures": {
    "color": "#ccc572",
    "image": {
      "null": 3, 
      "my-datapack:tiles.sand1.png": 1, 
      "my-datapack:tiles.sand2.png": 1
    },
    "note": "Null used to allow just the color to be rendered for performance"
  }
}
```
### Tile Movement
A tile can affect a unit's movements. You can define if a tile is traversable or not and define the weight of a tile. For example, a unit with 4 remaining moves may move through 4 tiles with weight 1, or two tiles with weights 2, 3.  

A unit may move into any traversable cell so long as it has at-least 1 remaining move. e.g. a unit could move into a tile with weight 3 but then not move again after it as it has an effect remaining range of -2. This is intended to allow units with only 1 range to move through a patch of high weighted tiles.

 - `weight`: (Optional) The tile's movement weight, defaults to 1.
 - `traversable`: (Optional) Whether or not the tile is traversable. If false, a unit may not pass through the tile, defaults to true.
 - `notes`: (Optional) Has no effect.


**[Attributes](#attributes)**   
Movement weight `movement.weight`   
***

> Example of a height weighted tile
```json
{
  "name": "Forest",
  "movement": { "weight": 3 }
}
```

> Example of a non-traversable tile
```json
{
  "name": "Deep Water",
  "movement": { "traversable": false }
}
```

### Tile Neighbours
Map generation uses a function called '[Wavefunction collapse](https://robertheaton.com/2018/12/17/wavefunction-collapse-algorithm/)', in which all tiles have a defined set of possible neighboring tiles. Once a tile is selected, all surrounding tiles have their possible id's filtered down and so one. This method of map generation makes it very easy to generate a map with predefined rules in comparison to a perlin noise approach which would be far harder to add constraints. 

In order to know which tiles may surround another tile, you must define which tiles may connect to one another. Each tile has a defined probability which allows you to influence the rate at which tiles spawn. Furthermore, you may seed the generation via the config file to ensure a consistent map.

> Example tiles which prevents water from touching grass.
```json
{
  "name": "Grass",
  "neighbours": {
    "my-datapack:grass": 8,
    "my-datapack:sand": 1
  }
}

{
  "name": "Sand",
  "neighbours": {
    "my-datapack:grass": 1,
    "my-datapack:water": 1
  }
}

{
  "name": "Water",
  "neighbours": {
    "my-datapack:sand": 1,
    "my-datapack:water": 2
  }
}
```


__Troubleshooting__
If you're running into map generation issues, make sure that both tile that may connect to one-another, both reference the other tile in their neighbours.

## Resources

## Mechanics
### Tags
Tags are a way to help interoperability between datapacks. 
They can be used as a placeholder to define a generic unit that may be used.

For example, each tile defines its neighbours. 
Without knot knowing all possible datapacks there could possibly be, it would be impossible to allow
your datapack to seamlessly connect to another pack's tiles. 
However, tags allow you to define that a given tile may connect to a, for example, 'tag:deep_water'.
Any tile which contains the tag 'tag:water' may be used. 

All tags will be prefixed with "tag:" if not already given.

### Attributes
Units and Tiles have attributes assigned to them which may affect the in game behavior (see [Units](#units) and [Tiles](#tiles) for more information about specific attributes).  

Attributes may be assigned, updated and accessed at any point in the game allowing you to add more features and functionality into your datapack. For example, you may have a tank unit which has the ability to drop a land mind on a tile, then if another unit moves to this tile, that tile explodes. This could be done by giving the tank an [ability](#abilities) to set it's current tile's `has-landmine` attribute to 1 using the action `{'modify': 'tile.has-landmine', 'set': 1}`. That tile should also have a trigger for on unit enter, which checks if the `tile.has-landmine` equals `1`, if so, damage everyone.

You may declare attributes in the tile/unit file which allows you to define an initial attribute value and an optional icon. If you provide an icon, then that attribute will be shown in game when the user selects a unit. Please note, attributes do not need to be declared in order to be used, they can be created ad-hoc.

 - `id`: The id of the attribute. This must begin in a letter and may contain letter, numbers of hyphens. Letters must be lowercase.
 - `name`: The name of the attribute which may be shown in the UI
 - `default`: (Optional) The default value of the value assigned when entities and tiles are created. If not provided, the value will be 0.
 - `icon`: (Optional) The icon used in the UI.
 - `notes`: (Optional) Has no effect.

>Example attributes
```json
{
  "name": "worker",
  "attributes": [
    { "id": "wood", "name": "Wood", "default": 0, "icon": "my-datapack:ui.attributes.wood.png" }
  ]
}
```

### Triggers
Triggers allow you to create functionality based on various game events. This allows you to create event driven functions such as decreasing an entity's health then it moves.

The following triggers exists:
 - `turn`: Triggered when any turn begins.
 - `turn-end`: Triggered when any turn ends.
 - `enter`: Triggered when a unit enters a tile.
 - `leave`: Triggered when a unit leaves a tile.
 - `game`: Triggered when the game starts.
 - `death`: Triggered when the unit dies.
 - `kill`: Triggered when the unit get's a kill.
 - `attack`: Triggered when the unit attacks another.
 - `attacked`: Triggered when the unit get's attacked by another.
 - `friendly-turn`: (Unit only) Triggered when the player's turn begins.
 - `friendly-turn-end`: (Unit only) Triggered when the player's turn ends.
 - `enemy-turn`: (Unit only) Triggered when the enemies turn begins.
 - `enemy-turn-end`: (Unit only) Triggered when the enemies turn ends.
 - `spawn`: (Unit only) Triggered when the unit spawns.
 - `round`: Occurs each time a new round starts (once each team has had their go).

> Example of decreasing health when the unit moves.
```json
{
  "name": "Ferrari",
  "triggers": {
    "enter": [
      {"modify": "self.health", "sub": 10}
    ]
  }
}
```

> Increasing the health of nearby units.
```json
{
  "name": "Medic",
  "triggers": {
    "friendly-turn": [
      {"modify": "friendlies.health", "add": 10}
    ]
  }
}
```

> Change tile colour when the turn ends.
```json
{
  "name": "Painter",
  "triggers": {
    "turn-ends": [
      {"modify": "tile.background.color", "set": "#ff0000"}
    ]
  }
}
```

### Abilities
Abilities allow units to execute an action any number of times, so long as the constraints are met. This could enable your unit to, for example, farm some kind of plant if the tile isn’t on has a predefined growth stage. It is encouraged to add reasons into your enabled conditions to show to the user why they cannot perform an ability.  

Abilities have the following keys:
 - `name`: The name shown in the UI
 - `icon`: The resource used as an icon
 - `enabled`: List of conditions which much be met for the action to be run.
 - `hidden`: List of conditions which if met will hide the ability in the ui.
 - `actions`: List of actions to be executed if the ability is ran.

> Example of attributes a farming character might use
```
{
  'name': 'Farmer',
  'abilities': [
    {
      'name': 'Water',
      'icon': 'datapack:ui.icons.abilities.water'
      'enabled': [{'if': 'self.watered', 'eq': 0}]
      'actions': [
        {'modify': 'tile.growth-stage', 'add': 1},
        {'modify': 'self.watered', 'set': 1},
      ]
    },
    {
      'name': 'Plant',
      'icon': 'datapack:ui.icons.abilities.plant'
      'enabled': [{'if': 'tile', 'not-tagged': 'tag:has-crop'}]
      'actions': [
        {'modify': 'tile', 'add-tag': 'tag:has-crop'},
        {'modify': 'tile.growth-stage', 'set': 0}
      ]
    },
    {
      'name': 'Harvest',
      'icon': 'datapack:ui.icons.abilities.harvest'
      'hidden': [{'if': 'tile', 'not-tagged': 'tag:has-crop'}],
      'enabled': [{'if': 'tile.growth-stage', 'gte': 12}]
      'actions': [
        {'modify': 'self.crops', 'add': 1},
        {'modify': 'tile', 'remove-tag': 'tag:has-crop'},
      ]
    }
  ], 
  'triggers': {
    'turn': [
      {'modify': 'self.watered', 'set': 0}
    ]
  }
}
```
### Upgrades
Upgrade are very similar to abilities such that they allow you to implement one time actions that a unit may run. You can incorporate typical update behaviour into this such as prerequisites upgrades and other logic to either hide or disable an upgrade. It is encouraged to add reasons into your enabled conditions to show to the user why they cannot perform an upgrade. 

Upgrades have the following keys:
    `id`: An optional id given to the upgrade which allows you to reference a required id.
    `name`: The name shown in the UI
    `icon`: The resource used as an icon
    `enabled`: List of conditions which much be met for the action to be run.
    `hidden`: List of conditions which if met will hide the ability in the ui.
    `actions`: List of actions to be executed if the ability is ran.
    `requires`: List of required upgrades a unit needs before this is enabled.
    `notes`: Has no effect.

> Max Health Example
```json
{
  "name": "Example",
  "upgrades": [
    {
      "id": "max-health-1",
      "name": "Max Health 1",
      "actions": [{"modify": "self.health.max", "multiply": 1.1}]
    },
    {
      "id": "max-health-2",
      "name": "Max Health 2",
      "requires": ["max-health-1"],
      "actions": [{"modify": "self.health.max", "multiply": 1.1}]
    },
    {
      "id": "max-health-3",
      "name": "Max Health 3",
      "requires": ["max-health-2"],
      "actions": [{"modify": "self.health.max", "multiply": 1.1}]
    }
  ]
}
```

> Limiting Upgrades to one per turn
```json
{
  "name": "Example",
  "upgrades": [
    {
      "id": "max-health-1",
      "name": "Max Health 1",
      "enabled": [{"if": "self", "not-tagged": "tag:upgraded", "reason": "Max one upgrade per turn."}],
      "actions": [{"modify": "self.health.max", "multiply": 1.1}]
    },
    {
      "id": "max-health-2",
      "name": "Max Health 2",
      "requires": ["max-health-1"],
      "enabled": [{"if": "self", "not-tagged": "tag:upgraded", "reason": "Max one upgrade per turn."}],
      "actions": [{"modify": "self.health.max", "multiply": 1.1}]
    },
    {
      "id": "max-health-3",
      "name": "Max Health 3",
      "requires": ["max-health-2"],
      "enabled": [{"if": "self", "not-tagged": "tag:upgraded", "reason": "Max one upgrade per turn."}],
      "actions": [{"modify": "self.health.max", "multiply": 1.1}]
    }
  ],
  "triggers": {
    "turn": [{"modify": "self", "remove-tag": "tag:upgraded"}]
  }
}
```

### Selectors

There are numerous different selectors each of which allow you to query aspects of the game. Selectors server the purpose of allowing you to write scripts which access or modify the game.
 - `self`: Get the unit calling selector.
 - `unit`: Get the unit in the same position as the tile calling the selector. 
 - `units`: Get the units in the world.
 - `friendlies`: Get the list of units in the world on the same team and the unit calling the selector. If this is being called on a tile or world instance, then this will return the units of the team's who turn it is.
 - `enemies`: Get the list of units in the world not on the same team and the unit calling the selector. If this is being called on a tile or world instance, then this will return the units of the team's who turn it is not.
 - `tile`: Get the tile the current unit is in.
 - `tiles`: Get all tiles in the world.
 - `commander`: Get the commander of the unit calling the selector.
 - `commanders`: Get all commanders in the game.
 - `commanders-friendly`: Get all the commanders on your team.
 - `commanders-enemy`: Get all commanders not on your team.
 - `closest`: Get the list of closest unit to the item calling the selector.
 - `closest-friendly`: Get the list of closest friendly to the item calling the selector.
 - `closest-enemy`: Get the list of closest enemy unit to the item calling the selector.
 - `world`: Get the world object (useful for setting global tags and attributes).

#### Selector Filtering
Selectors provide a basis for accessing various aspects of the game. However, they may not be granular enough for specific use cases. Filtering allows you to filter down the instances provided by the selector to instead access a subset of those instances. This would allow you to access instances with a specific id or tag or range.    
Available Filters:
 - id: Filter instances that match the given ids. If multiple id's are given, then the instances just have to match one of the listed ids.
 - tag: Filter instances that have a tag. Instances must have all tags listed.
 - range: Filter instances by a maximum range from the instance calling the selector.
 - min-range: Filter instances by a minimum range from the instance calling the selector.

> Selector filtering examples
```
tiles[tag=tag:has_bomb]  // Get all tiles tagged with 'tag:has_bomb'
closest[id=datapack:tank]  // get the closest tank 
units[range=3]  // Get all unit within a given range
```

#### Chained Selectors
Selectors can be chained together to get a selector from the perspective of another instance. This may be useful to access an enemy unit's commander based on the closest unit to the commander. Or, for example to get the tile which the enemies units resides within. `>` denotes the chaining from the perspective of what comes before the denotation. Filters can be used in combination with chains at every step of the way.

> Chained examples
```
closest-enemy>commander  // Get's the closest enemies commander
friendlies[tag=tag:example]>tile  // Get all tiles that friendly units with a specific tag are on
commanders>closest  // Get the closest unit to all commanders. (Note, this will return one unit per commander).
```

### Conditions
Conditions allow you to create constraints which prevent an action, upgrade or ability from running. Multiple conditions may be used together to create more advanced logic in your datapack. There are different conditionals (denoted by the conditional key used in the definition) which behave slightly differently. Comparisons have a range of different operators used to compare values:  

 - `equals` (`eq`): Checks if the values are the same.
 - `not-equals` (`ne`): Checks if the values are not the same.
 - `less-than` (`lt`): Checks if the values are less than. (Must be a number)
 - `less-than-equals` (`lte`): Checks if the values are less than or equal. (Must be a number)
 - `greater-than` (`gt`): Checks if the values are greater than. (Must be a number)
 - `greater-than-equals` (`gte`): Checks if the values are greater than or equal. (Must be a number)
 - `tagged`: Checks if the selection has a tag (cannot be used on attributes, and only works on the standard conditional).
 - `not-tagged`: Checks if the selection does not have a tag (cannot be used on attributes, and only works on the standard conditional).



#### Standard Conditional
The standard conditional (denoted with an ‘if’ allows you to compare a selector with a single value. This may be useful for evaluating whether the selected unit has a minimum required health before allowing for upgrades. Alternatively, you could check if the current tile has a specific tag before running an ability on the unit to interact with the tile.  

> Example of an action health restoration
```json
{ 
  "modify": "self.health",
  "conditions": [{"if": "self.healh", "lt": 10}],
  "set": 100
}
```

> Example tile modification
```json
{ 
  "modify": "tile",
  "conditions": [{"if": "tile", "has-tag": "tag:grown"}],
  "remove-tag": "tag:grown"
}
```

#### Count Conditional
This condition (denoted with keyword ‘count’) allows you to count the number on units retrieved from the select function to check if a function may be run. For example, maybe you want to check that the current unit is surrounding by a specific set of units before running an action. 

> Example of a unit formation
```json
{ 
  "modify": "self.health",
  "conditions": [{"count": "friendlies[id=surrounding,range=1]", "eq": 6}],
  "set": 500
}
```


### Actions
Actions contain actionable tasks which can be executed either through triggers, abilities or upgrades.

Every action may have a clause which prevents it from being executed even if triggered. 

Actions allow you to perform the following actions (each action may perform only one of the following tasks):
 - Modify a unit/tile's attributes
 - Spawn units
 - Write a message in the chat
 - Run particles.

#### Modify Attributes
Modifying a unit's attributes is very easy using the `modify` keywork in the action along with a corresponding function out of `set` (sets a value), `add` (adds a number to the pre-existing value), `sub`/`subtract` (subtracts a number to the pre-existing value), `mul`/`multiply` (multiply a number to the pre-existing value) and `reset` (reset an attribute to it's default or initial value).

# provide examples

## Advanced

### Object Overriding
Overriding allows your datapack to modify or be modified by another datapack (order will be chosen based on the config file).

By default, tiles, entities and resources will be assigned an id based on the file name prefixed with the datapack name. 
e.g. `velvet-dawn/entities/example.json` becomes `velvet-dawn:example`.
To assign a custom id must declare it in the json definition with the key `id`.
For resources, you must specify the overrides in a file named overrides.json within the resources directory.

By overriding the entities id, your custom entity will take its place everywhere.
This may lead to unexpected behaviour - particularly when many datapacks overriding things are loaded.
This functionality is expected to be used only for overriding resource files but may be used throughout datapacks.

**Example of entity/tile id overriding**
```json
{
   "id": "velvet-dawn:example",
   "name": "Example"
}
```

**TODO provide example**

### Object Extending
Datapacks allow for polymorphism making it far easier to construct
entities and files which share common features. For example, you may
want all your entities to all have an upgrade path for upgrading their max health.
It would be laborious store this in each file and particularly error-prone if you wanted to change all the values.
Instead, extending allows you to store one file with this upgrade path with all entities refer to.
Only file marked as `abstract` may be extended.

Only specific entities or tiles may be extended, tags will not work.

It may also be easier to name all your abstract files prefixed with '_' (although this has no affect on the game).

**Example**  
>my-datapack/entities/_max-health.json
```json
{
   "abstract": true,
   "health": {
      "max": 100
   }
}
```
>my-datapack/entities/entity_a.json
```json
{
   "name": "Entity a",
   "extends": ["my-datapack:_max-health"]
}
```
>my-datapack/entities/entity_b.json
```json
{
   "name": "Entity b",
   "extends": ["my-datapack:_max-health"]
}
```