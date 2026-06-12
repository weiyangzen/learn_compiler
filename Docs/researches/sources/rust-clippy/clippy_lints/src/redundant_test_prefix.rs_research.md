# Research: sources/rust-clippy/clippy_lints/src/redundant_test_prefix.rs

## Purpose
This file implements `REDUNDANT_TEST_PREFIX`, which warns when a `#[test]` function name redundantly starts with `test_`.

## Important APIs/Data Structures
The pass uses `is_test_function` to confirm test status, `name_conflicts` to find module or body conflicts after removing the prefix, and `is_invalid_ident` to reject invalid identifiers after trimming.

## Control Flow
`check_fn` only handles item functions, skips macro-expanded identifiers, checks the `test_` prefix, and verifies the function is compiled as a test. It then emits a lint. The suggestion is omitted for invalid names, changed to `<name>_works` when a conflict would occur, or set to the prefix-stripped name otherwise.

## Dependencies
It depends on HIR function metadata, rustc module item lookup, expression visitors, lexer identifier validation, edition keyword checks, symbols, and diagnostic suggestions.

## Integration Points
The lint only triggers when test code is compiled, for example with `cargo clippy --tests` or `--all-targets`. It participates in late function traversal.

## Risks
Renaming tests can break external references, snapshots, or filtering workflows. Applicability is `MaybeIncorrect`, and conflict detection includes same-module functions and same-name calls in the body to avoid accidental recursion.

## Test/Build Signals
Tests should include test and non-test functions, methods/closures, invalid names after trimming, keyword names, name conflicts, body calls, macro-expanded functions, and cargo test-target behavior. Build risks include test detection APIs and edition keyword APIs.
