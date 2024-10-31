Descendants of Terrain Height return an additional block height that is added to the zone specific height.

## Basic Height

Always returns 0, resulting in entirely flat zones.

```json
{
    "type": "ctgen:basic_height"
}
```

Or in Java:

```java
TerrainHeight terrain = new BasicHeight();
```

## Noise Height

Places a random layer of noise over the world. The noise value is multiplied by the threshold modifier of the biome.

```json
{
  "type": "ctgen:noise_height",
  "noise": {
    "octaves": [
      1.0
    ],
    "persistence": 1.0,
    "stretch": 1
  }
}
```

- `noise` - a noise codec
  - `octaves` - the octaves for the SimplexNoise. Will be applied in the specified order
  - `persistence` - multiplies the amplitude for each octave
  - `stretch` - stretch the noise in x and z direction

Or in Java:

```java
TerrainHeight terrain = new NoiseHeight(new Noise(List.of(1f), 1D, 1, 1));
```

---

## Registering Block Placer Types

You can also register a custom block placer using code similar to this one:

```java
public class BasicPlacer extends BlockPlacer {
  @NotNull
  private final Block value;

  public BasicPlacer(@NotNull Block value) {
    this.value = value;
  }

  public @NotNull Block get(SimplexNoise noise, double x, double y, double z, String layer) {
    return value;
  }

  @Override
  public @NotNull Block get(SimplexNoise noise, double x, double z, String layer) {
    return value;
  }

  public @NotNull Block getValue() {
    return value;
  }

  public static final Codec<BasicPlacer> CODEC = RecordCodecBuilder.create(instance -> instance.group(
          Codecs.BLOCK.fieldOf("value").forGetter(o -> o.value)
  ).apply(instance, instance.stable(BasicPlacer::new)));

  public static final ResourceLocation ID = new ResourceLocation(YourMod.MODID, "basic_placer");

  @Override
  protected Codec<BasicPlacer> codec() {
    return CODEC;
  }
}
```

To register the layer, just use this snippet:
```java
CTRegistries.BLOCK_PLACER.register(BasicPlacer.ID, BasicPlacer.CODEC);
```
