# Research: sources/rust/src/tools/compiletest/src/directives/auxiliary.rs

## Purpose

`auxiliary.rs` parses compiletest directives that request auxiliary crates, binaries, proc macros, and codegen backends. It centralizes the shape of `aux-*` directive data so collection, up-to-date checks, and runtest command construction can agree on auxiliary paths.

## Important APIs and Data Structures

- `AuxCrate` represents `//@ aux-crate: [modifier:]name=path`.
- `ProcMacro` represents `//@ proc-macro: [modifier:]path`.
- `AuxProps` stores `builds`, `bins`, `crates`, `proc_macros`, and optional `codegen_backend`.
- `AuxProps::all_aux_path_strings()` yields every directly referenced auxiliary path for timestamp checks.
- `parse_and_update_aux()` detects relevant directives and appends or sets parsed values.

## Control Flow

Callers pass every `DirectiveLine` through `parse_and_update_aux()`. Non-auxiliary lines return immediately. Matching lines are parsed with `Config` name-value helpers, then inserted into the appropriate `AuxProps` field. `aux-codegen-backend` overwrites the optional backend path if present.

## Dependencies

The module depends on directive-name constants from the parent, `Config` parsing helpers, `DirectiveLine`, and `util::static_regex` for parsing `aux-crate` and `proc-macro` values.

## Integration Points

`directives.rs` re-exports `AuxCrate` and `AuxProps`. `handlers.rs` invokes `parse_and_update_aux()` when building `TestProps`. `make_test_description()` also parses aux directives during collection so `lib.rs` can include auxiliary files in up-to-date checks.

## Risks

The regex accepts empty name/path fragments if the surrounding syntax matches, so downstream consumers must still handle bad filenames. Invalid `aux-crate` syntax panics. `aux-codegen-backend` is singular and last parsed value wins. Up-to-date checks only see directly declared auxiliaries, not transitive auxiliary dependencies.

## Test and Build Signals

`directives/auxiliary/tests.rs` validates parsing with and without extern modifiers and the invalid `aux-crate` panic. Broader build signals are successful UI tests that use `aux-build`, `aux-crate`, `proc-macro`, and auxiliary codegen backends.
