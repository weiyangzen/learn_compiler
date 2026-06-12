# Research: sources/rust/compiler/rustc_session/src/config/externs/tests.rs

## Purpose

This file unit-tests parsing of `--extern` argument strings by `split_extern_opt`.

## Important APIs/Data Structures

The tests construct `EarlyDiagCtxt` and `UnstableOptions`, call `split_extern_opt`, and assert the returned `ExternOpt` fields. Nested tests use `UnstableOptions { namespaced_crates: true, ..Default::default() }`.

## Control Flow

`test_split_extern_opt` checks combinations of options, crate name, and path. `test_split_extern_opt_invalid` checks too many colons and disallowed nested crates. `test_split_extern_opt_nested` checks `foo::bar` with and without options/path when namespaced crates are enabled. `test_split_extern_opt_nested_invalid` checks rejection of `foo::bar::baz`.

Failed parse results are cancelled after `assert!(is_err())` so diagnostics do not leak as unhandled errors in the test harness.

## Dependencies

The file depends on `PathBuf`, the parent `split_extern_opt`, `EarlyDiagCtxt`, and `UnstableOptions`.

## Integration Points

These tests protect the parser used by `config.rs::parse_externs`, particularly before semantic handling of `--extern` options and canonicalized paths.

## Risks

The tests verify field splitting but not the later semantic constraints in `parse_externs`, such as `noprelude` requiring a path or `-Z unstable-options` gating. They also do not assert exact diagnostic messages.

## Test/Build Signals

Four `#[test]` functions are defined and run as part of the `rustc_session` unit test build.
