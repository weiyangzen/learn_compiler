# Research: sources/rust/src/tools/compiletest/src/runtest/codegen_units.rs

## Purpose
This module validates codegen unit partitioning by comparing rustc `-Zprint-mono-items` output against expected `MONO_ITEM` annotations encoded as compiletest errors.

## Important APIs/Data Structures
- `TestCx::run_codegen_units_test` compiles the test and performs all comparison logic.
- Local `MonoItem` holds the item name, expected/actual codegen unit set, and original display string.
- `str_to_mono_item`, `codegen_units_to_str`, and disambiguator-removal helpers normalize actual output for comparison.
- `PREFIX` is `MONO_ITEM ` and `CGU_MARKER` is `@@`.

## Control Flow
The runner asserts no revisions, compiles without executing, and fails on compile errors. It filters stdout lines beginning with `MONO_ITEM`, replaces the absolute test path with `TEST_PATH`, parses actual mono items, and parses expected items from `errors::load_errors`. It then reports missing items, unexpected items, and items assigned to the wrong CGUs before issuing a fatal error when any category is nonempty.

## Dependencies
It uses `HashSet`, `static_regex`, compiletest `errors`, and the crate-level `fatal` macro. Rustc command behavior is supplied by `TestMode::CodegenUnits` in `make_compile_args`, which adds `-Zprint-mono-items` and human-readable CGU names.

## Integration Points
The module is dispatched from `runtest.rs` for `TestMode::CodegenUnits`. It relies on compiletest's expected-error parser as a convenient source of expected mono item lines rather than ordinary `.stderr` files.

## Risks
- CGU name parsing is regex-based and assumes current rustc naming conventions.
- Path normalization only replaces the test file path, so other absolute paths in mono item names may leak.
- Revisions are rejected, so tests needing variant-specific CGU expectations need separate files.

## Test/Build Signals
Passing tests compile successfully and have exact item membership plus optional exact CGU-set matches. Failure output lists missing, unexpected, and wrong-CGU groups before terminating.
