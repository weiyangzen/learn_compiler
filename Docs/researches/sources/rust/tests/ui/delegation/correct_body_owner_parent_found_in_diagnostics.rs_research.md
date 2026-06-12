# Research: sources/rust/tests/ui/delegation/correct_body_owner_parent_found_in_diagnostics.rs

## Purpose
This negative UI test ensures diagnostics from delegated method bodies are attributed to the correct body owner and parent context.

## Important APIs/Data Structures
`InvariantRef<'a, T>` has an associated const `NEW` incorrectly initialized with missing `new`. `Trait` defines `foo`, `bar`, and `meh`. `Z(u8)` delegates `<u8 as Trait>::{foo, bar, meh}` with a body referencing undeclared lifetime `'a`.

## Control Flow
Compilation first reports the bad associated const initializer, then expands delegation bodies and reports repeated lifetime, trait-bound, and type mismatch errors.

## Dependencies
It uses `std::marker::PhantomData` and `fn_delegation`.

## Integration Points
The test targets delegation body ownership in diagnostics, const block context, undeclared lifetime reporting, and trait-bound diagnostics.

## Risks
Diagnostic deduplication or body owner changes may alter the number or placement of errors without changing semantic invalidity.

## Test/Build Signals
Expected signal is compile failure with errors for missing `new`, undeclared `'a`, unsatisfied `u8: Trait`, and mismatched types.
