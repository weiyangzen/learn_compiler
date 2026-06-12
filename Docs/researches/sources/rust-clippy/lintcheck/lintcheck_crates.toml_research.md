# Research: sources/rust-clippy/lintcheck/lintcheck_crates.toml

## Purpose
Lintcheck TOML input/configuration. Lintcheck crate-source inventory used to choose external crates for Clippy regression runs.

## Important APIs/Data Structures
Important structures/keys: crates, recursive. Crate source entries may specify name, version, git URL/hash, local path, options, online link template, and recursive ignore settings.

## Control Flow
Lintcheck reads this file through `input::read_crates`, turns entries into sorted source descriptors, then downloads, clones, or copies the specified crates before running Clippy.

## Dependencies
Depends on TOML parsing, crates.io/git/local paths, and lintcheck source-preparation logic.

## Integration Points
Integrated by `lintcheck/src/main.rs`, CI lintcheck jobs, and the `Popular` subcommand output format.

## Risks
Risks include stale crate versions, unavailable network sources, invalid source-field combinations, or options that no longer match Cargo/Clippy behavior.

## Test/Build Signals
Signals are successful lintcheck source preparation and generated lintcheck logs.
