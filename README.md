# Factory Game V3

This repository ships the Rust/Bevy factory simulation and browser viewer.
Runtime art lives with the viewer in `crates/factory_shell/assets/`.

## Validation

Run the lightweight migration baseline:

```bash
just test
```

That verb runs the repo's pre-commit baseline and Rust workspace tests with a
bounded timeout. CI calls the same bounded script directly.

The headless Rust slice can also run directly:

```bash
just cargo-run run --scenario iron-bars --ticks 6
```

The compact game is playable headlessly over a line-oriented JSON protocol,
one request per line in and one response per line out:

```bash
just play
```

## Deployment

Source CI builds the repo-root Dockerfile and uploads its web root as the `site`
artifact on every push to `main` (`build-site`, COI-4985). The image packages the
Trunk-built Wasm bundle behind unprivileged nginx. `coilyco/deploy` publishes the
artifact to S3, served at https://factory.coilyco.dev/.

Validate the image locally:

```bash
just image-build
```

## Inventory

See [docs/FEATURES.md](docs/FEATURES.md) for the current feature inventory and migration surface.

## See also

- [AGENTS.md](AGENTS.md)
- [docs/FEATURES.md](docs/FEATURES.md)
- [justfile](justfile)
