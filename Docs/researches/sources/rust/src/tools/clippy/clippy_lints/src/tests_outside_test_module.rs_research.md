# Research: sources/rust/src/tools/clippy/clippy_lints/src/tests_outside_test_module.rs

## Purpose

Implements the restriction `TESTS_OUTSIDE_TEST_MODULE` lint, warning when a `#[test]` function is not inside a `#[cfg(test)]` module.

## Important APIs/Data Structures

The stateless pass uses `FnKind`, function bodies, `is_in_test_function`, and `is_in_cfg_test` to determine whether a non-closure function is a test and whether its HIR id is nested in cfg-test context.

## Control Flow

`check_fn` skips closures, checks if the body belongs to a test function, then lints the function span when no cfg-test module contains it. The diagnostic notes that the function should move into a testing module.

## Dependencies

Depends on Clippy test-detection utilities, HIR function hooks, body ids, spans, and late lint diagnostics.

## Integration Points

Integrates with Rust's unit test idiom rather than compile behavior. It is a restriction lint and therefore assumes projects want test code isolated behind `#[cfg(test)]`.

## Risks

Some projects intentionally keep tests outside cfg-test modules, especially integration-like or doctest-adjacent setups. Attribute macro transformations may affect detection depending on HIR visibility.

## Test/Build Signals

Tests should include plain `#[test]` outside modules, inside `#[cfg(test)] mod tests`, nested modules, closures, non-test functions, and alternate cfg/test attribute placements.
