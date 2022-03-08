A simple server-side mod developed for [Fabric](https://fabricmc.net/).

## Features

- Extinguish candles
  - when rained on,
  - as time passes.
- Configuration per-world through gamerules.

### Planned

- [ ] Implement file-based configurations for modders, modpack creators, and datapack wizards.
- [ ] Simplify and complete project before packaging (JiJ) up into original mod [Totally Lit](https://github.com/realguyman/totally_lit).

## Configuration

| Gamerule                    | Type    | Default |
|-----------------------------|---------|---------|
| burnDuration                | Integer | `18000` |
| doCandlesExtinguishInRain   | Boolean | `true`  |
| doCandlesExtinguishOverTime | Boolean | `true`  |

**NOTE:** The `burnDuration` gamerule must be between `6000` and `168000` ticks.