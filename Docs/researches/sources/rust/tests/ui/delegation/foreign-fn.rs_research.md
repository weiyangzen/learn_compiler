# Research: sources/rust/tests/ui/delegation/foreign-fn.rs

## Purpose
This negative test checks delegation from foreign functions and the resulting safety/type behavior.

## Important APIs/Data Structures
Module `to_reuse` declares an `unsafe extern "C"` block with `default_unsafe_foo`, `unsafe_foo`, and explicitly `safe_foo`. A list delegation imports all three.

## Control Flow
`main()` tries to assign each delegated item to a safe `extern "C" fn()` pointer. The unsafe delegated functions produce mismatched type errors; the safe function assignment is expected to pass.

## Dependencies
It uses `fn_delegation`, foreign function declarations, `deny(unsafe_op_in_unsafe_fn)`, and `deny(unused_unsafe)`.

## Integration Points
The file tests delegation of extern block items, safety propagation, and function pointer coercion diagnostics.

## Risks
Changes to default safety of foreign items or delegation safety preservation can alter which assignments fail.

## Test/Build Signals
Expected signal is compile failure with mismatched type errors for `default_unsafe_foo` and `unsafe_foo`, not for `safe_foo`.
