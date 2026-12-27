# Upperworld

(THIS PLUGIN WAS VIBECODED)

Paper 1.21.11 plugin that raises the End build limit to Y=2031 and generates
floating islands above the End. Other dimensions are not changed.

- **Regular islands** from Y=600 up. They get larger and more common with height, from
  about 24 to 220 blocks wide by default. Every island has its own shape and one of 14 biomes.
- **Paradise islands** around Y=1800, about 500 blocks wide, with rounded edges, giant trees,
  lakes and one of 4 biomes. Each lake feeds a waterfall that ends in a closed pool on
  an island in the Y=600 range. Water never goes below that pool.

## Biomes

| Regular islands | |
|---|---|
| `end_grove` | Purple End forest |
| `blossom_woods` | Pink cherry trees and flowers |
| `autumn_woods` | Orange and red trees between warm rocks |
| `azure_woods` | Turquoise trees and sea-green rocks |
| `crimson_woods` | Deep red trees and rocks |
| `willow_grove` | Green willows, broad old trees and mossy rocks |
| `pale_woods` | Grey trees with white trunks, some of them dead |
| `crystal_garden` | Large purple crystals overgrown with leaves |
| `amethyst_fields` | Pale crystal plains with a few trees |
| `frozen_spires` | Leaning spires of ice that never melt |
| `red_canyon` | Orange rock pillars, table rocks and arches |
| `white_rocks`, `basalt_rocks` | Nothing but white or dark rocks |
| `barren_end` | Bare End stone |

| Paradise islands | Giant trees |
|---|---|
| `paradise` | Purple |
| `blossom_paradise` | Pink |
| `autumn_paradise` | Golden and red |
| `emerald_paradise` | Green |

How common each one is can be changed in `config.yml`.

## Install

1. Back up the server's End world.
2. Copy `Upperworld-0.5.0.jar` into `plugins`.
3. Fully restart the server. `/reload` is not enough.
4. Edit the files in `plugins/Upperworld` if needed, then restart again.

## Update from Upperworld's Old versions

1. Stop the server and back up its End world.
2. Replace `Upperworld-0.4.0.jar` with `Upperworld-0.5.0.jar` in `plugins`. Never start the
   server without either of them, because that deletes everything above Y=255 in the End.
3. Start the server. The new biomes are added to `config.yml`, and your settings are kept.

Islands stay where they were and keep their shape. Islands that were only partly generated can
continue with another biome.

## Files in plugins/Upperworld

| File or folder | Purpose |
|---|---|
| `config.yml` | Heights, island sizes, and which biomes islands use |
| `biomes/` | One file per biome. `paradise.yml` explains every setting |
| `schematics/` | Litematica files with the trees and rocks used by the biomes |
| `generated-datapack/` | Written by the plugin. Do not edit or delete it |

## Add a biome

1. Copy a file in `biomes`, for example `end_grove.yml` to `my_biome.yml`.
2. Change its colors, blocks, plants, objects or mobs. To use a biome from the game or
   from another datapack instead of a new one, set `use-existing-biome`.
3. Add `my_biome: 5` to `islands.biomes` or `paradise.biomes` in `config.yml`. Higher
   numbers make a biome more common.
4. Restart the server and check the log. Mistakes in a biome file are reported there,
   and a biome that cannot be used is left out.

Biomes created by the plugin are named `upperworld:<file name>` in the game.

## Add trees or rocks

DISCLAIMER: ASSETS ARE OBTAINED FROM HORACE CREATIONS (https://www.horacecreations.com/store?category=assets)

Put a Litematica file saved in Minecraft 1.21.11 into `schematics` and set its name in a
biome file. One file can contain several objects as long as they do not touch each other.
Saved mobs are ignored. Objects that are too big for an island are not used on it.

- `foliage-color` colors the leaves of oak, jungle, acacia, dark oak and mangrove. Other leaves
  always keep their own color.
- Avoid objects made of plants such as wheat, nether wart or coral, and blocks that fall. They
  break as soon as something changes next to them.
- Save leaves with `persistent=true`, or they can decay.
- An object on regular islands that is taller than 46 blocks changes the height of all island
  layers, so new islands no longer line up with existing chunks.

## Good to know

- Removing the plugin or lowering `max-build-y` permanently deletes everything
  above the new limit. Back up first.
- If the plugin cannot start, for example because `config.yml` is broken, it stops the
  server before any world is loaded. Otherwise the End would lose everything above Y=255.
  The log explains what to fix.
- Changes only affect newly generated End chunks. Next to chunks that already exist, an
  island can be cut off in a straight line.
- No islands are generated within 192 blocks of the center or between 700 and 1350
  blocks from it, to protect the dragon fight and the End gateways. Because of their
  size, paradise islands start about 1650 blocks from the center. See `safe-zones`.
- After updating from vanilla, the first start may log "Ignoring heightmap data ...
  size does not match" for old End chunks. This is expected.
- The plugin stops water from freezing in the End. Without it, the game would slowly
  turn the lakes into ice because of their height.
- The height applies to every world using the `minecraft:the_end` dimension type,
  including extra End worlds made by other plugins. Islands only generate in the
  main End.
- The trees and rocks in `schematics` come from third-party packs. Check their licenses
  before you publish this plugin.

## Performance

Islands are computed per chunk on Paper's worker threads, with no repeating tasks.
Water is placed already settled, so waterfalls do not cause block updates.
The bundled trees only use blocks that stay in place, and their leaves never decay or
recalculate. For faster chunk generation, lower `highest-diameter` or raise `highest-gap`.

## Build

Requires JDK 21 and Gradle: `gradle build`. The jar is written to `build/libs`.
