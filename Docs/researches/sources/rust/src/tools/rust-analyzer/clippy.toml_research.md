# Research: sources/rust/src/tools/rust-analyzer/clippy.toml

## Purpose
This Clippy configuration enforces project-specific restrictions that complement the workspace lint levels in `Cargo.toml`. It steers code toward rust-analyzer's preferred hashers and toolchain command wrapper.

## Important APIs/Data Structures
The file defines `disallowed-types` and `disallowed-methods`. Disallowed types are `std::collections::HashMap`, `std::collections::HashSet`, and `std::collections::hash_map::RandomState`. The disallowed method is `std::process::Command::new`.

## Control Flow
When Clippy runs, it reads this configuration and emits diagnostics if code uses the disallowed APIs. Each disallowed entry includes a reason that appears with the lint diagnostic.

## Dependencies
The policy depends on local alternatives: `FxHashMap`, `FxHashSet`, `BuildHasherDefault<FxHasher>`, and `toolchain::command`. It also depends on Clippy's `disallowed_types` and `disallowed_methods` lint support.

## Integration Points
This file applies across crates when Clippy is run from the rust-analyzer workspace. It reinforces patterns visible in `base-db` and `cfg`, where rustc hash types are used for deterministic and faster maps/sets.

## Risks
The restrictions can reject standard-library APIs in tests or small helper code unless explicitly allowed. The `Command::new` restriction is behavioral: bypassing `toolchain::command` could lose the enforced working-directory choice.

## Test/Build Signals
The main signal is a clean `cargo clippy` run. Build-only commands do not validate this file; it is specifically exercised by Clippy.
