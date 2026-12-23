# Differences and known issues

## Still to be tested

- A dedicated server with several players.
- Long games. Automated tests cover the content, recipes, the smeltery, tools, placing blocks and what is sent to players, but not hours of play.

## Differences with the NeoForge version

- **Creative tabs** are sorted by id and do not have their own search box.
- **Slimy wood** can also be mined with an axe, besides the shovel.
- **Enderference** does not stop teleports made with commands.
- **Ender Dragon:** its experience is not multiplied by the modifiers that do so.
- **Stacked tanks** are filled one at a time as items.
- **Energy** of tools is not available to other mods.
- **Configuration** files use the `.json5` format.
- **Data packs** written for the NeoForge version must change their conditions to `fabric:load_conditions`.
- **Loot modifiers** in data packs go in `data/<id>/mantle/loot_modifiers`.
- **Fluids of other mods** that register no texture are not drawn.
