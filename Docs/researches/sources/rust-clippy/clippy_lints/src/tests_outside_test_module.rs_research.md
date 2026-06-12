# Research: sources/rust-clippy/clippy_lints/src/tests_outside_test_module.rs

## Purpose
Implements the `TESTS_OUTSIDE_TEST_MODULE` restriction lint. It warns when a `#[test]` function is not inside a module or context guarded by `#[cfg(test)]`.

## Important APIs/Data Structures
`TestsOutsideTestModule` is a late lint. It uses `FnKind`, function body ids, and Clippy helpers `is_in_test_function` and `is_in_cfg_test`.

## Control Flow
`check_fn` skips closures, checks whether the current function is recognized as a test function, then verifies whether its body is inside a `cfg(test)` context. A diagnostic with a note is emitted on the function span when the test is outside such a module.

## Dependencies
The lint depends on HIR function callbacks, rustc `LocalDefId`/body ids, and Clippy's test/cfg detection utilities.

## Integration Points
It integrates with Rust test attributes and cfg traversal through Clippy utilities rather than manually parsing attributes in this file.

## Risks
The lint encodes a project-organization preference. Some crates intentionally place tests next to code without a test module; those users must allow the restriction lint.

## Test/Build Signals
No inline tests are present. UI tests should cover bare test functions, nested `#[cfg(test)] mod tests`, closure exclusion, non-test functions, and other cfg arrangements.
