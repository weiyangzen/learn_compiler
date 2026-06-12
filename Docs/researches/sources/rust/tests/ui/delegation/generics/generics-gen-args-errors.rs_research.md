# Research: sources/rust/tests/ui/delegation/generics/generics-gen-args-errors.rs

## Purpose
This negative test provides broad coverage for invalid generic arguments on delegated functions and trait methods.

## Important APIs/Data Structures
`test_1` delegates local generic `foo` and tests invalid call-site generic arguments. `test_2` tests invalid generic arguments in `reuse foo::<...>` declarations. `test_3` tests invalid trait and method generic arguments for delegated trait method `Trait::foo`.

## Control Flow
Compilation reports errors for excessive lifetimes/types/consts, wrong generic kind ordering, unresolved types/lifetimes, use of outer generics in nested reuse, and placeholders in item signatures.

## Dependencies
It uses `fn_delegation`, const generics, lifetime generics, generic bounds, local modules, and diagnostic deduplication.

## Integration Points
This file stress-tests delegation generic argument parsing, lowering, validation, and diagnostics across declaration and call sites.

## Risks
The test intentionally contains many independent errors; diagnostic recovery changes can affect later errors.

## Test/Build Signals
Expected signal is compile failure with the annotated generic argument count, kind, unresolved-name, and outer-generic diagnostics.
