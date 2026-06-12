# Research: sources/rust/src/tools/rustfmt/src/cargo-fmt/test/targets.rs

## Purpose
This test module validates target discovery for `cargo fmt`, especially recursive formatting of workspace members and local path dependencies.

## Important APIs/Data Structures
`ExpTarget` records expected path, edition, and kind. Tests construct `CargoFmtStrategy::All` calls and compare returned `BTreeSet<Target>` entries against canonicalized fixture paths under `tests/cargo-fmt/source`.

## Control Flow
Helper `assert_correct_targets_loaded` builds a manifest path, calls `get_targets`, asserts the target count, and checks each expected target. Nested modules cover divergent crate and directory names and workspace/path-dependency layouts from different manifest starting points.

## Dependencies
It depends on cargo metadata, fixture Cargo projects, filesystem canonicalization, and the parent cargo-fmt target model.

## Integration Points
The tests cover `get_targets_recursive`, local dependency traversal, workspace package inclusion, and `Target::from_target` path/edition/kind extraction.

## Risks
The test relies on fixture availability outside this source subset and on Cargo metadata behavior. It covers `All` strategy heavily but not every branch of root-only or hitlist selection in the visible excerpt.

## Test/Build Signals
Passing cargo-fmt tests show recursive target discovery includes local dependencies and workspace packages without missing expected target files.
