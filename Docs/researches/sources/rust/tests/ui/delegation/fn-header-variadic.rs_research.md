# Research: sources/rust/tests/ui/delegation/fn-header-variadic.rs

## Purpose
This negative test confirms delegation to C-variadic functions is disallowed.

## Important APIs/Data Structures
It defines local unsafe extern C variadic `to_reuse::variadic_fn` and imports auxiliary `fn_header_aux::variadic_fn_extern`. Both are delegated at module scope.

## Control Flow
Compilation reports delegation errors, while `main()` still typechecks calls and function pointer coercions against the names to exercise their signatures.

## Dependencies
It uses `c_variadic`, `fn_delegation`, auxiliary crate `fn-header-aux.rs`, and ignores the GCC backend.

## Integration Points
The test validates delegation feature restrictions while preserving C-variadic type checking.

## Risks
If variadic delegation is later supported, this should become a positive signature-preservation test.

## Test/Build Signals
Expected signal is errors for both local and external C-variadic delegation attempts.
