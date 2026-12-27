# Features

What `factory-game-v3` currently ships.

## Inventory

- **Completed Rust migration** - the C# tree, Unity-only plugins, and Unity
  asset tree are gone.
- **Rust simulation workspace** - catalog, rules, and headless runner for
  mining, factories, inserters, dispatch, construction, routes, and power.
- **Headless play** - `factory_cli play` drives the compact loop over JSON
  lines.
- **Compact first-playable loop** - a 16x16 freight yard with roads, factories,
  trucks, market demand, and unlocks.
- **Session persistence** - a versioned save in browser storage or a native
  file.
- **Bevy/Wasm planning surface** - native and browser play by mouse, touch,
  keyboard, and an accessible DOM panel.
- **Runtime factory art** - fifteen sprites with colored fallbacks.
- **Deployment radars and remote coal plants**.
- **50x50 world and sustained operation**.
- **Scenario fixtures and liveness** - fixture catalog and a liveness field that flags stranded products.
- **Site artifact** - `build-site` uploads the web image's web root on every main push, and
  `coilyco/deploy` publishes it to S3 (COI-4985).
- **Validation** - `just test` runs pre-commit and the Rust workspace tests, and CI runs the same check through `scripts/test-gate.sh`.

## See also

- [README.md](../README.md)
- [AGENTS.md](../AGENTS.md)
- [`justfile`](../justfile)
