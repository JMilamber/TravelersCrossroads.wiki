# Learning about Data Packs
See the [Minecraft Wiki DataPack](https://minecraft.wiki/w/Data_pack) page and/or the [ResourceLocation#Namespaces](https://minecraft.wiki/w/Resource_location#Namespaces) page to learn more about datapacks.

There are also plenty of good tutorials on youtube.

***
# Adding new PathStyles and StructureOffsets

## Folder Structure
New path style and structure offset .json files should be placed in the the following folder structure inside your datapack:
For example, a new path style named "magma_style.json" and a new structure offset named "jungle_temple_offset.json"
```
data
└───pack_name
    └───travelers_crossroads
        ├───path_style
        |   └───structure_offset
        └───structure_offset
            └───jungle_temple_offset.json
```

Replace "pack_name" with your data pack namespace.

***

# Overwriting mod files

## Folder Structure
```
data
└───travelers_crossroads
    ├───advancement
    |   └───recipes
    |       └───misc
    |           └───cairn.json
    ├───loot_table
    |   └───blocks
    |       └───cairn.json
    ├───neoforge
    |   └───biome_modifier
    |       └───path_start_biomes.json
    ├───recipe
    |   └───cairn.json
    ├───tags
    |   ├───block
    |   |   ├───biome
    |   |   |   └───path_start_avoid_biome.json
    |   |   └───structure
    |   |       ├───default_offset_structures.json
    |   |       ├───mansion_offset_structures.json
    |   |       ├───path_structures.json
    |   |       ├───village_offset_structures.json
    |   |       └───zero_offset_structures.json
    |   └───worldgen
    |       ├───sparse_gravel_style.json
    |       └───stone_bricks_style.json
    ├───travelers_crossroads
    |   ├───path_style
    |   |   ├───default_style.json
    |   |   ├───desert_style.json
    |   |   ├───rustic_style.json
    |   |   ├───sparse_gravel_style.json
    |   |   └───stone_bricks_style.json
    |   └───structure_offset
    |       ├───default_offset.json
    |       ├───mansion_offset.json
    |       ├───village_offset.json
    |       └───zero_offset.json
    └───worldgen
        ├───configured_feature
        |   └───configured_road.json
        └───placed_feature
            └───placed_road.json

```

## Base files and their contents
### default_style.json 
```
{
  "type": "travelers_crossroads:percent_style",
  "biomes": "#minecraft:is_overworld",
  "main_block_chance": 60,
  "main_path_block": {
    "type": "minecraft:simple_state_provider",
    "state": {
      "Name": "minecraft:dirt_path"
    }
  },
  "pathSize": "SMALL",
  "skip_block_chance": 10,
  "texture_block_chance": 30,
  "texture_blocks": [
    {
      "Name": "minecraft:gravel"
    },
    {
      "Name": "minecraft:coarse_dirt"
    }
  ]
}
```
### desert_style.json
```
{
  "type": "travelers_crossroads:percent_style",
  "biomes": "#c:is_desert",
  "main_block_chance": 60,
  "main_path_block": {
    "type": "minecraft:simple_state_provider",
    "state": {
      "Name": "minecraft:sandstone"
    }
  },
  "pathSize": "SMALL",
  "skip_block_chance": 10,
  "texture_block_chance": 30,
  "texture_blocks": [
    {
      "Name": "minecraft:gravel"
    },
    {
      "Name": "minecraft:sandstone_slab",
      "Properties": {
        "type": "bottom",
        "waterlogged": "false"
      }
    }
  ]
}
```
### rustic_style.json
```
{
  "type": "travelers_crossroads:percent_style",
  "biomes": "#minecraft:is_forest",
  "main_block_chance": 60,
  "main_path_block": {
    "type": "minecraft:simple_state_provider",
    "state": {
      "Name": "minecraft:dirt_path"
    }
  },
  "pathSize": "MINI",
  "skip_block_chance": 10,
  "texture_block_chance": 30,
  "texture_blocks": [
    {
      "Name": "minecraft:oak_planks"
    },
    {
      "Name": "minecraft:oak_stairs",
      "Properties": {
        "facing": "north",
        "half": "bottom",
        "shape": "straight",
        "waterlogged": "false"
      }
    },
    {
      "Name": "minecraft:coarse_dirt"
    }
  ]
}
```
### sparse_gravel_style.json
```
{
  "type": "travelers_crossroads:sparse_style",
  "biomes": "#c:is_temperate/overworld",
  "main_path_block": {
    "type": "minecraft:simple_state_provider",
    "state": {
      "Name": "minecraft:gravel"
    }
  },
  "pathSize": "MINI",
  "texture_blocks": [
    {
      "Name": "minecraft:coarse_dirt"
    }
  ]
}
```
### stone_bricks_style.json
```
{
  "type": "travelers_crossroads:percent_style",
  "biomes": "#minecraft:is_overworld",
  "main_block_chance": 60,
  "main_path_block": {
    "type": "minecraft:simple_state_provider",
    "state": {
      "Name": "minecraft:stone_bricks"
    }
  },
  "pathSize": "MEDIUM",
  "skip_block_chance": 10,
  "texture_block_chance": 30,
  "texture_blocks": [
    {
      "Name": "minecraft:mossy_stone_bricks"
    },
    {
      "Name": "minecraft:mossy_stone_bricks"
    },
    {
      "Name": "minecraft:stone_brick_slab",
      "Properties": {
        "type": "bottom",
        "waterlogged": "false"
      }
    },
    {
      "Name": "minecraft:cobblestone"
    }
  ]
}
```