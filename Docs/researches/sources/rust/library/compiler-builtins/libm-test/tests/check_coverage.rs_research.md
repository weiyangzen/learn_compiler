# Research: sources/rust/library/compiler-builtins/libm-test/tests/check_coverage.rs

## Purpose

Verifies that the macro-generated operation list covers the expected function inventory and that API-list generation has not drifted.

## Important APIs/Data Structures

A local `callback!` macro inserts each `fn_name` emitted by `libm_macros::for_each_function!` into a `HashSet`. `test_for_each_function_all_included` compares that set against `../../etc/function-list.txt`. `ensure_list_updated` runs `../etc/update-api-list.py --check` outside CI.

## Control Flow

The coverage test reads the function list, ignores comment lines, populates `tested` via macro expansion, and panics with missing names if any listed function is absent from `ALL_OPERATIONS`. The update test skips in CI, otherwise invokes Python from `CARGO_MANIFEST_DIR` to verify generated API metadata.

## Dependencies

The file depends on `std::collections::HashSet`, `std::process::Command`, environment/path utilities, `libm_macros`, and `libm_test::ci()`. It references function-list and update-api-list files by relative path but does not implement operation metadata itself.

## Integration Points

This is the guardrail for `op.rs`, `case_list.rs`, and any macro-driven test generation. It ensures new libm functions are represented in the shared macro inventory before tests silently omit them.

## Risks

The equality assertion is partly commented because compiler-builtins integration still needs updates; therefore extra generated names may not be caught as strictly as missing names. The Python check can be skipped on CI and depends on local Python availability for non-CI runs.

## Test/Build Signals

Signals are normal Rust test failures indicating missing function entries or stale generated API data. On CI, a stderr message indicates the Python check is skipped because it is expected to run separately.
