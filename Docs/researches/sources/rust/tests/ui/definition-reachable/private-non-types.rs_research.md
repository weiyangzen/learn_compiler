# Research: sources/rust/tests/ui/definition-reachable/private-non-types.rs

## Purpose
This check-pass stability test ensures private modules, imports, and fields that may be accessible to opaque macros do not require public stability annotations.

## Important APIs/Data Structures
The crate enables `decl_macro` and `staged_api`, marks itself stable, aliases `std` as `local_std`, imports `Copy` as `LocalCopy`, defines private module `private_mod`, and public struct `A` with `pub(crate) f`.

## Control Flow
There is no runtime behavior beyond empty `main()`. Public stable macro `m()` has an empty body.

## Dependencies
It depends on staged API attributes and `std::marker::Copy` through a private import.

## Integration Points
The test connects stability checking, private non-type definitions, macro opacity, and reachability rules.

## Risks
Removing `staged_api` or crate stability attributes would bypass the intended stability checker path.

## Test/Build Signals
Expected signal is successful checking with no missing-stability diagnostics for private modules/imports/fields.
