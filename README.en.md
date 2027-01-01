# CE-Addon-StorageDrawers

[简体中文](README.md) · English · [Plugin JAR](https://github.com/LoscX-X/CE-Addon-StorageDrawers/releases/download/v26.3.0-dev/CE-Addon-StorageDrawers.jar) · [CE pack](https://github.com/LoscX-X/CE-Addon-StorageDrawers/releases/download/v26.3.0-dev/CE-Addon-StorageDrawers-CE-resources.zip) · [Release notes](https://github.com/LoscX-X/CE-Addon-StorageDrawers/releases/tag/v26.3.0-dev) · [Report an issue](https://github.com/LoscX-X/CE-Addon-StorageDrawers/issues)

![Illustration of wooden storage drawers with one, two and four compartments](assets/drawers.png)

This port of [StorageDrawers](https://github.com/jaquadro/StorageDrawers) brings visible bulk storage to Paper servers running CraftEngine. Sort mining loot into drawers and read the counts on the front. A compacting drawer shares one inventory across iron blocks, ingots and nuggets, so you can deposit nine ingots and take out one block.

## Installation

Use **Paper 26.3, Java 25 and CraftEngine 26.10-SNAPSHOT**. Download both the plugin JAR and the matching CE pack from the [v26.3.0-dev preview](https://github.com/LoscX-X/CE-Addon-StorageDrawers/releases/tag/v26.3.0-dev). You can also [build the plugin from source](BUILD.md).

1. Stop the server, remove the previous plugin JAR and place `CE-Addon-StorageDrawers.jar` in `plugins/`.
2. Extract `CE-Addon-StorageDrawers-CE-resources.zip` into `plugins/CraftEngine/resources/`. Check that `plugins/CraftEngine/resources/storagedrawers/pack.yml` exists.
3. Start the server and run `/ce reload all`. Have players load the generated resource pack. If using the CraftEngine client mod, set `resource-pack.generate-mod-assets` to `true` in CraftEngine before generating the pack.
4. Open **StorageDrawers · 储物抽屉** in the CraftEngine item browser. Place an oak drawer and try storing and retrieving cobblestone. The in-game menus are in Chinese.

A compatible CoreProtect build is optional at runtime. It adds container logging and `inspect` queries.

**Upgrading an existing server?** Back up the world and the previous CE pack first. This update gives 22 items Chinese display names and keeps all item IDs unchanged. Existing items that retain their old names may stack separately from new ones.

## Controls

Aim at a compartment on the front of a drawer.

| Action | Result |
| --- | --- |
| Right-click | Store the items in your hand |
| Right-click the same compartment again within half a second | Store matching items from your inventory until the drawer is full |
| Left-click | Take one item |
| Sneak + left-click | Take up to one stack |
| Sneak + right-click with an empty hand | Open the storage and upgrade menu |

Choose full-depth or half-depth drawers, customize them at a framing table and lock item types with keys. Link drawers with a controller and trim, then use hoppers or magnet upgrades to collect items. Breaking a drawer normally preserves its contents and upgrades in the dropped item.

[Default settings](src/main/resources/config.yml) show counts on drawer fronts and hide the overhead display. Adjust `display.front-quantity-default` and `aim-hologram.enabled` independently.

## API and license

Use [`StorageDrawersApi.get()`](src/main/java/com/cendreal/storagedrawers/api/StorageDrawersApi.java) or Bukkit’s `ServicesManager` on the server thread. The API operates on loaded chunks and supports inventory changes, upgrades, settings and [events](src/main/java/com/cendreal/storagedrawers/api/event).

This project uses [GPL-3.0](LICENSE). Upstream StorageDrawers code and assets retain [Justin Aquadro’s MIT notice](src/main/resources/licenses/StorageDrawers-MIT.txt).
