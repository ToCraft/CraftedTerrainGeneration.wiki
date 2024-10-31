Block placer place blocks within the defined [Layer](Layers).
In most cases, you can also replace the [Basic Placer](#basic-placer) codec directly with its block.

## Basic Placer

Always places the same Block:

```json
{
    "type": "ctgen:basic",
    "value": "minecraft:grass_block"
}
```

Or in Java:

```java
BlockPlacer grassPlacer = new BasicPlacer(Blocks.GRASS_BLOCK);
```

## Noise Placer

Places a Block by checking a defined noise and it's thresholds.
A block will be placed if the calculated noise value is higher than the threshold value.

```json
{
  "type": "ctgen:noise",
  "noise": {
    "octaves": [
      1.0
    ],
    "persistence": 1.0,
    "stretch": 1,
    "stretch_y": 1
  },
  "default": "minecraft:brown_concrete",
  "values": {
    "-0.5": "minecraft:orange_concrete",
    "0.0": "minecraft:red_concrete"
  }
}
```

- `noise` - a noise codec
  - `octaves` - the octaves for the SimplexNoise. Will be applied in the specified order
  - `persistence` - multiplies the amplitude for each octave
  - `stretch` - stretch the noise in x and z direction
  - `stretch_y` - stretch the noise in y direction
- `default` - block that will be placed if the noise value is not inbound of any threshold
- `values` - map where thresholds are mapped to blocks. Each threshol

Or in Java:

```java
BlockPlacer concretePlacer = new NoisePlacer(new Noise(List.of(1f), 1D, 1, 1), Map.of(-0.5D, Blocks.ORANGE_CONCRETE, 0D, Blocks.RED_CONCRETE));
```