To get started with a custom data pack that uses CTGen, you need to have a basic understanding on how a data pack is structured. For reference, reach out to the [Minecraft Wiki](https://minecraft.wiki/w/Data_pack).
Your data pack structure should look like this:

```
<data pack name>
├── data
│   ├── <namespace>
│   │   └── worldgen
│   │       ├── map_based                       -- everything connected to CTGen belongs into this directory
│   │       │   ├── maps                        -- here are your custom maps saved
│   │       │   │   └── <custom_map>.png
│   │       │   └── zones                       -- this is where you save custom zones
│   │       │       ├── zone_a.json
│   │       │       ├── zone_b.json
│   │       │       ├── zone_c.json
│   │       └── world_preset
│   │           └── <custom_preset>.json        -- this world preset should configure the CTGen chunk generator
│   └── minecraft
│       └── tags
│           └── worldgen
│               └── world_preset
│                   └── normal.json             -- make the world preset available in the selection menu
├── pack.mcmeta
└── pack.png
```

Note that `pack.png`, the `<custom_preset>.json` and the tag specification are only required so the ChunkGenerator can be read as a custom world preset. Of course, you can also use it in other use cases, such as custom dimensions, but I'll only explain custom world presets here, since the process is nearly the same.

## Zones

Zones are intended to tell CTGen, what specifications and biomes are mapped to what color on the map image.
Here's the general file structure for a Zone:

```json5
{
  "biome": "minecraft:deep_ocean",
  "color": {                                  // color on the map in RGB
    "b": 85,
    "g": 35,
    "r": 0
  },
  "deepslate_block": "minecraft:deepslate",   // block to be placed between bedrock and deepslate level
  "stone_block": "minecraft:stone",           // block to be placed between deepslate level and surface - 4
  "dirt_block": "minecraft:dirt",             // block to be placed between surface - 4 and surface
  "surface_block": "minecraft:grass_block",   // top-layer block
  "height": 10,                               // additional height, added to the surface level. Will be modified by transition
  "perlin_multiplier": 6.0,                   // how strongly the noise can swing -> 6 means, hills are up to 6 blocks high, thales can be up to 6 blocks deep. Will be modified by transition
  "threshold_modifier": 6,                    // zone specific value for the default threshold modifier. Will be modified by transition
  "pixel_weight": 1                           // only used for upscaling. A higher weight causes the zone to more aggressively spread
}
```

## Generator

The settings define the most important things for the chunk generator and values that are persistent throughout the zones.
Since many parameters might be complicated at first, it's recommended to start using the ones below.
Here's an example implementation in a world preset:
```json5
{
  "dimensions": {
    "minecraft:overworld": {
      "type": "minecraft:overworld",
      "generator": {                                  // this is where the actual ChunkGenerator settings start
        "type": "ctgen:map_based_chunk_generator",    // important, tells Minecraft to use the CTGen Chunk Generator
        "settings": {
          "biome_map": "<namespace>:<custom_map>",    // the id of your map image
          "default_map_biome": "<namespace>:zone_a",  // a default biome. Will be used for chunks outside the map image
          "zones": [                                  // list all zones that should be used for generation. Don't add more than one zone with the same color!
            "<namespace>:zone_a",
            "<namespace>:zone_b",
            "<namespace>:zone_c"
          ],
          "pixels_are_chunks": true,                  // if true, the map image will be upscaled. Use with caution! you might rather upscale the image before putting it into the data pack! A pixel of a map that can be read by the ChunkGenerator must equal 4 blocks.
          "default_threshold_modifier": 6,            // divide through 16 and add to the cave threshold, that's the threshold on the surface. Divide through 0.2 for the bedrock threshold
          "deepslate_level": 0,                       // the level where deepslate ends
          "surface_level": 66,                        // the default surface level if there won't be noise nor zone-specific height
          "min_y": -32,                               // lowest possible y where blocks can still be placed
          "gen_height": 256,                          // highest y value to where the ChunkGenerator should place blocks
          "sea_level": 64,                            // the sea level- if the surface is below this point, it'll be filled with water
          "transition": 31,                           // how large the transition should be. Modify with caution! A high value might result that it seems like the ChunkGenerator skips thin zones as rivers!
          "noise_stretch": 250,                       // stretch the SimplexNose- high value results in large mountains and so on, but doesn't affect their height!
          "noise_detail": 3,                          // how many octaves of SimplexNoise should be executed- the higher the value, the more crumbled the world will look like
          "spawn_pixel_x": 0,                         // pixel on the map image that should be parsed as 0 | 0 in game. note that this is the pixel position on the upscaled image, if "pixels_are_chunks" == true
          "spawn_pixel_y": 0,                         // see above
          "cave_carver": [                            // each cave carver will be applied - in most cases, you only need one.
            {
              "octaves": [                            // the octaves for the SimplexNoise to apply
                1.0,
                0.5
              ],
              "cave_stretch_xz": 63,                  // stretches the SimplexNoise in X-Z-Direction
              "cave_stretch_y": 47,                   // stretches the SimplexNoise in Y-Direction
              "threshold": 0.55                       // value between -1 and 1. 1 = everything is a cave, -1 = nothing is a cave
            }
          ]
        }
      }
    }
  }
}
```