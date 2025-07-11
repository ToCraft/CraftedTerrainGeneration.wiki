# Zones

1. this unordered seed list will be replaced by toc as unordered list
{:toc}

## Registering Zones via Data Packs

Zones are intended to tell CTGen, what specifications and biomes are mapped to what color on the map image.
Here's the general file structure for a Zone:

```json
{
  "biome": "minecraft:deep_ocean",
  "color": "#002355",
  "terrain_modifier": 6.0,
  "pixel_weight": 1
}
```

Here's a detailed explanation of each parameter:

| Parameter          | Description                                                                                                                                                                                                                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `color`            | required, color on the biome map in hex decimal layout (RGB)                                                                                                                                                                                                                                    |
| `biome`            | required, the biome the color is mapped to                                                                                                                                                                                                                                                      |
| `terrain_modifier` | optional *(default: 4)*, in addition to the height on the [heightmap](Starting-with-Data-Packs#custom-map), a noise value is added. This defines  how strongly the noise can swing -> 6 means, hills are up to 6 blocks high, thales can be up to 6 blocks deep. Will be modified by transition |
| `pixel_weight`     | optional *(default: 1)*, this is only used for preprocessing. A higher weight causes the zone to more aggressively spread                                                                                                                                                                       |

---

## Prebuild


You can view all Zones that are shipped with CTGen in the [source code](https://github.com/ToCraft/CraftedTerrainGeneration/tree/main/common/src/main/generated/data/ctgen/worldgen/map_based/zones).
Those zones are used by [Elarth](https://github.com/ToCraft/Elarth).
They are also listed here:

* `ctgen:lake` - ![#0053d9](https://placehold.co/15x15/0053d9/0053d9.png) - lake at the sea level
* `ctgen:river` - ![#0162ff](https://placehold.co/15x15/0162ff/0162ff.png) - river at the sea level
* `ctgen:ocean` - ![#002a67](https://placehold.co/15x15/002a67/002a67.png) - ocean at the sea level
* `ctgen:deep_ocean` - ![#002355](https://placehold.co/15x15/002355/002355.png) - deep ocean at the sea level
* `ctgen:frozen_river` - ![#5791f0](https://placehold.co/15x15/5791f0/5791f0.png) - frozen river at the sea level
* `ctgen:frozen_lake` - ![#4e7ecc](https://placehold.co/15x15/4e7ecc/4e7ecc.png) - frozen lake at the sea level
* `ctgen:stony_flats` - ![#828c82](https://placehold.co/15x15/828c82/828c82.png) - flat stony area
* `ctgen:snowy_flats` - ![#d9d9d9](https://placehold.co/15x15/d9d9d9/d9d9d9.png) - flat snowy area
* `ctgen:snowy_slopes` - ![#c0c0c0](https://placehold.co/15x15/c0c0c0/c0c0c0.png) - similar to plains but with snow
* `ctgen:snowy_mountains` - ![#a8a8a8](https://placehold.co/15x15/a8a8a8/a8a8a8.png) - big mountains that are snowed in
* `ctgen:plains` - ![#395f39](https://placehold.co/15x15/395f39/395f39.png) - plains biome
* `ctgen:forest` - ![#2b462b](https://placehold.co/15x15/2b462b/2b462b.png) - forest biome
* `ctgen:hills` - ![#979797](https://placehold.co/15x15/979797/979797.png) - transition between normal terrain (as taiga, plains, forest, ...) and `ctgen:mountains`
* `ctgen:mountains` - ![#828282](https://placehold.co/15x15/828282/828282.png) - big stony mountains
* `ctgen:desert` - ![#a5ab36](https://placehold.co/15x15/a5ab36/a5ab36.png) - desert biome
* `ctgen:badlands` - ![#545438](https://placehold.co/15x15/545438/545438.png) - custom badlands biome
* `ctgen:badlands_mountains` - ![#464735](https://placehold.co/15x15/464735/464735.png) - mountains with custom badlands biome

If you want to use any of these Zones in java, use the `Zones` class:
```java
public final class Zones {
    // Northern Continent
    public static final ResourceKey<Zone> STONY_FLATS = getKey("stony_flats");
    public static final ResourceKey<Zone> SNOWY_FLATS = getKey("snowy_flats");
    public static final ResourceKey<Zone> SNOWY_SLOPES = getKey("snowy_slopes");
    public static final ResourceKey<Zone> SNOWY_MOUNTAINS = getKey("snowy_mountains");
    public static final ResourceKey<Zone> FROZEN_LAKE = getKey("frozen_lake");
    public static final ResourceKey<Zone> FROZEN_RIVER = getKey("frozen_river");
    // Eastern Continent
    public static final ResourceKey<Zone> PLAINS = getKey("plains");
    public static final ResourceKey<Zone> FOREST = getKey("forest");
    public static final ResourceKey<Zone> HILLS = getKey("hills");
    public static final ResourceKey<Zone> MOUNTAINS = getKey("mountains");
    public static final ResourceKey<Zone> LAKE = getKey("lake");
    // Western Continent
    public static final ResourceKey<Zone> DESERT = getKey("desert");
    public static final ResourceKey<Zone> BADLANDS = getKey("badlands");
    public static final ResourceKey<Zone> BADLANDS_MOUNTAINS = getKey("badlands_mountains");
    // General Water Biomes
    public static final ResourceKey<Zone> RIVER = getKey("river");
    public static final ResourceKey<Zone> OCEAN = getKey("ocean");
    public static final ResourceKey<Zone> DEEP_OCEAN = getKey("deep_ocean");
}
```

---

# Registering Zones in Java

To create a custom zone in java, use code, similar to the following:
```java
new ZoneBuilder().setBiome(getBiome(context, Biomes.STONY_SHORE)).setColor(new Color(130, 140, 130)).build();
```

Zones created in Java must be registered by bootstrapping them in to `CTRegistries.ZONES_KEY` during the `runData` task.
No matter if running on Forge, Fabric or NeoForge, code similar to this one will be required:
```java
public final class Zones {
    public static final ResourceKey<Zone> OCEAN = getKey("ocean");
    public static final ResourceKey<Zone> DEEP_OCEAN = getKey("deep_ocean");
    
    public static void bootstrap(@NotNull BootstapContext<Zone> context) {
        context.register(OCEAN, new ZoneBuilder().setBiome(getBiome(context, Biomes.OCEAN)).setColor(new Color(0, 42, 103)).setHeight(-35).setTerrainModifier(16).build());
        context.register(DEEP_OCEAN, new ZoneBuilder().setBiome(getBiome(context, Biomes.DEEP_OCEAN)).setColor(new Color(0, 35, 85)).setHeight(-60).setTerrainModifier(33).build());
    }

    private static @NotNull Holder<Biome> getBiome(@NotNull BootstapContext<?> context, ResourceKey<Biome> biome) {
        return context.lookup(Registries.BIOME).getOrThrow(biome);
    }

    private static @NotNull ResourceKey<Zone> getKey(String name) {
        return ResourceKey.create(CTRegistries.ZONES_KEY, new ResourceLocation(YourMod.MODID, name));
    }
}
```

For Fabric, this code snippet is used in CTGen:
```java
public final class CTGDataGen implements DataGeneratorEntrypoint {
    private static final RegistrySetBuilder BUILDER = new RegistrySetBuilder().add(CTRegistries.ZONES_KEY, Zones::bootstrap);

    @Override
    public void onInitializeDataGenerator(@NotNull FabricDataGenerator generator) {
        FabricDataGenerator.Pack pack = generator.createPack();
        // generate zones
        pack.addProvider((FabricDataGenerator.Pack.RegistryDependentFactory<DataProvider>) (output, registriesFuture) ->
                new RegistriesDatapackGenerator(output, registriesFuture.thenComposeAsync(registries -> CompletableFuture.supplyAsync(() -> {
                    RegistryAccess.Frozen frozen = RegistryAccess.fromRegistryOfRegistries(BuiltInRegistries.REGISTRY);
                    return BUILDER.buildPatch(frozen, registries);
                }))));
    }
}
```

For Forge, it would look like the following code:
```java
@Mod.EventBusSubscriber(modid = MyMod.MOD_ID, bus = Mod.EventBusSubscriber.Bus.MOD)
public class DataGenerators {
    @SubscribeEvent
    public static void gatherData(GatherDataEvent event) {
        DataGenerator generator = event.getGenerator();
        PackOutput packOutput = generator.getPackOutput();
        CompletableFuture<HolderLookup.Provider> lookupProvider = event.getLookupProvider();

        generator.addProvider(event.includeServer(), new MyRegistryDataProvider(packOutput, lookupProvider));
    }
}

public class MyRegistryDataProvider extends DatapackBuiltinEntriesProvider {
    private static final RegistrySetBuilder BUILDER = new RegistrySetBuilder().add(CTRegistries.ZONES_KEY, Zones::bootstrap);

    public ModWorldGenProvider(PackOutput output, CompletableFuture<HolderLookup.Provider> registries) {
        super(output, registries, BUILDER, Set.of(AGoTMod.MOD_ID));
    }
}
```

Continue with [Preprocessing Maps](Preprocessing-Maps.md){:.heading.flip-title}
{:.read-more}