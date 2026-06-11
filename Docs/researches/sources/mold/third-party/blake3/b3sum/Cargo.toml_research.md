# Research: sources/mold/third-party/blake3/b3sum/Cargo.toml

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/third-party/blake3/b3sum/Cargo.toml`
Purpose: manifest for the `b3sum` CLI. Important symbols/config: version `1.8.2`; local path dependency on `blake3` with features `mmap` and `rayon`; CLI deps `anyhow`, `clap` with `derive`/`wrap_help`, `hex`, `rayon-core`, `wild`; feature pass-throughs `neon`, `prefer_intrinsics`, `pure`. Dependencies/integration: this crate is the command-line front end packaged by the release workflows. Risks/study notes: CLI always enables mmap+rayon support from the library unless built `--no-default-features` in tests.
