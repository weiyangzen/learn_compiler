# Research: sources/rust/tests/ui/debuginfo/impl-copy-function-debuginfo-58463.rs

## Purpose
This run-pass regression test covers issue 58463, ensuring debuginfo generation handles a function returning `impl Copy` where the concrete value is a function item.

## Important APIs/Data Structures
`foo() -> impl Copy` returns the function item `foo` itself. `main()` calls `foo()` and discards the result.

## Control Flow
Execution enters `main()`, evaluates `foo()`, and exits. No recursive call happens because `foo` without parentheses is a function item value.

## Dependencies
The test depends on opaque `impl Trait`, function item types, and `-C debuginfo=2`.

## Integration Points
It exercises rustc's representation of opaque return types and function-item concrete types in debuginfo.

## Risks
Changing `foo` to call itself would create recursion and alter the regression. The distinction between function item and function call is essential.

## Test/Build Signals
Expected signal is successful compile and run under full debuginfo.
