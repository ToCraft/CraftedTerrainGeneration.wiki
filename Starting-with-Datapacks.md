To get started with a custom datapack that uses CTGen, you need to have a basic understanding on how a datapack is structured. For reference, reach out to the [Minecraft Wiki](https://minecraft.wiki/w/Data_pack).
Your Datapack structure should look like this:

~~~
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
│   │           └── <custom_preset>.json
│   └── minecraft
│       └── tags
│           └── worldgen
│               └── world_preset
│                   └── normal.json             -- this world preset should configure the CTGen chunk generator
├── pack.mcmeta
└── pack.png
~~~

Note that `pack.png`, the `<custom_preset>.json` and the tag specification are only required so the ChunkGenerator can be read as a custom world preset. Of course you can also use it in other use cases, such as custom dimensions, but I'll only explain custom world presets here, since the process is nearly the same.