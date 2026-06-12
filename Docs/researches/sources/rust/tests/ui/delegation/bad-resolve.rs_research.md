# Research: sources/rust/tests/ui/delegation/bad-resolve.rs

## Purpose
This negative UI test validates name resolution and item-kind diagnostics for malformed `reuse` declarations.

## Important APIs/Data Structures
`Trait` defines associated const `C`, associated type `Type`, static method `bar`, and method `foo`. `F` implements `Trait`; `S(F)` attempts invalid delegations inside its `Trait` impl and at module scope.

## Control Flow
The file is not meant to run. Compilation resolves each `reuse` path and emits expected errors for constants, associated types, missing methods, missing functions, unresolved prefixes, and invalid `crate` placement.

## Dependencies
It uses only `#![feature(fn_delegation)]`.

## Integration Points
The test exercises parser/lowering resolution for trait items, impl-local delegation, glob/list path prefixes, and diagnostic wording.

## Risks
The expected diagnostics are dense and order-sensitive. Changes in associated item classification may require updating multiple annotations.

## Test/Build Signals
Expected signal is compile failure with the listed errors, including missing `Type`, item-kind mismatches, unresolved method/function names, and invalid path diagnostics.
