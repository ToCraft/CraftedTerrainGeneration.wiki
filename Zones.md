You can view all Zones that are shipped with CTGen in the [source code](https://github.com/ToCraft/CraftedTerrainGeneration/tree/main/common/src/main/generated/data/ctgen/worldgen/map_based/zones).

To register a custom zone, take a look at [Starting with Data Packs](Starting-with-Datapacks#Zones).
To create a custom zone in java, use code, similar to the following:
```java
new ZoneBuilder().setBiome(getBiome(context, Biomes.STONY_SHORE)).setColor(new Color(130, 140, 130)).setDirtBlock(Blocks.STONE).setSurfaceBlock(Blocks.STONE).setHeight(12).build();
```

Zones created in Java must be registered by bootstrapping them in to `CTRegistries.ZONES_KEY` during the `runData` task.
No matter if running on Forge, Fabric or NeoForge, code similar to this one will be required:
```java
public final class Zones {
    public static final ResourceKey<Zone> OCEAN = getKey("ocean");
    public static final ResourceKey<Zone> DEEP_OCEAN = getKey("deep_ocean");
    
    public static void bootstrap(@NotNull BootstapContext<Zone> context) {
        context.register(OCEAN, new ZoneBuilder().setBiome(getBiome(context, Biomes.OCEAN)).setColor(new Color(0, 42, 103)).setSurfaceBlock(Blocks.SAND).setHeight(-35).setTerrainModifier(16).setCarverModifier(26).build());
        context.register(DEEP_OCEAN, new ZoneBuilder().setBiome(getBiome(context, Biomes.DEEP_OCEAN)).setColor(new Color(0, 35, 85)).setHeight(-60).setTerrainModifier(33).setCarverModifier(26).build());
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

---

Here's a list of all Zones that are implemented by CTGen, mapped to its id, color on a map and a small description.
These Zones are also used by Elarth.

* `ctgen:lake` - <span style="color:rgb(0, 83, 217)">&#9632;</span> - lake at the sea level
* `ctgen:river` - <span style="color:rgb(1, 98, 255)">&#9632;</span> - river at the sea level
* `ctgen:ocean` - <span style="color:rgb(0, 42, 103)">&#9632;</span> - ocean at the sea level
* `ctgen:deep_ocean` - <span style="color:rgb(0, 35, 85)">&#9632;</span> - deep ocean at the sea level
* `ctgen:frozen_river` - <span style="color:rgb(87, 145, 240)">&#9632;</span> - frozen river at the sea level
* `ctgen:frozen_lake` - <span style="color:rgb(78, 126, 204)">&#9632;</span> - frozen lake at the sea level
* `ctgen:stony_flats` - <span style="color:rgb(130, 140, 130)">&#9632;</span> - flat stony area
* `ctgen:snowy_flats` - <span style="color:rgb(217, 217, 217)">&#9632;</span> - flat snowy area
* `ctgen:snowy_slopes` - <span style="color:rgb(192, 192, 192)">&#9632;</span> - similar to plains but with snow
* `ctgen:snowy_mountains` - <span style="color:rgb(168, 168, 168)">&#9632;</span> - big mountains that are snowed in
* `ctgen:plains` - <span style="color:rgb(57, 95, 57)">&#9632;</span> - plains biome
* `ctgen:forest` - <span style="color:rgb(43, 70, 43)">&#9632;</span> - forest biome
* `ctgen:hills` - <span style="color:rgb(151, 151, 151)">&#9632;</span> - transition between normal terrain (as taiga, plains, forest, ...) and `ctgen:mountains`
* `ctgen:mountains` - <span style="color:rgb(130, 130, 130, 217)">&#9632;</span> - big stony mountains
* `ctgen:desert` - <span style="color:rgb(165, 171, 54)">&#9632;</span> - desert biome
* `ctgen:badlands` - <span style="color:rgb(84, 84, 56)">&#9632;</span> - custom badlands biome
* `ctgen:badlands_mountains` - <span style="color:rgb(70, 71, 53)">&#9632;</span> - mountains with custom badlands biome

---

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