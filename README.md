# Duck Crates (Fabric 1.21.11)

Server-side mod (players need nothing installed). Uses Mojang mappings.

## Build
Easiest: generate a fresh 1.21.11 project at https://fabricmc.net/develop/template/ (Mojang mappings, Java 21),
then copy `src/main/java/com/duck/crates/*` and `src/main/resources/fabric.mod.json` over it.
Or use the included Gradle files (`gradle wrapper` first), then `./gradlew build` -> `build/libs/duckcrates-1.0.0.jar`.
Drop the jar in the server's `mods/` folder with Fabric API.

## Use (op only)
1. `/duck crates create [id]` -> GUI. Put kit shulkers in the top 5 rows. Bottom row: tripwire hook toggles
   "requires key", paper "Link" gives you a breeze rod. Right-click a block with the rod to link it
   (sneak + right-click a linked block with the rod to unlink).
2. `/duck keys create [id]` -> GUI. Put the item the key should look like in the left slot, click the chest to
   cycle which crate it opens, click the emerald.
3. `/duck playtime set <keyId>` -> every 25 min (change with `/duck playtime minutes <n>`) each player gets that key.
4. `/duck keys give <id> [players] [amount]` to hand keys out manually.

Players: right-click a linked crate with its key to get a random kit (key is consumed). No key = it won't open.
Left-click a crate to preview the kits. Linked blocks can't be broken except by an admin sneaking.

Data lives in `config/duck-crates/`.
