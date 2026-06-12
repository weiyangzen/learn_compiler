# Research: sources/rust-clippy/tests/workspace_test/module_style/pass_mod_with_dep_in_subdir/src/more/mod.rs

## Purpose
Module root for `more`.

## Important APIs/Data Structures
Exports `foo` and `inner` child modules.

## Control Flow
Rust loads this from `mod more;` in main, then exposes children for path checks.

## Dependencies
Depends on `more/foo.rs` and `more/inner/mod.rs`.

## Integration Points
Connects nested module files to the binary fixture.

## Risks
Removing exports breaks `main` references.

## Test/Build Signals
Build success confirms module paths are valid.
