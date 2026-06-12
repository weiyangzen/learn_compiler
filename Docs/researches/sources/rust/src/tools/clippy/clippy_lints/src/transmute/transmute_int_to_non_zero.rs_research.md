# Research: sources/rust/src/tools/clippy/clippy_lints/src/transmute/transmute_int_to_non_zero.rs

## Purpose
Implements `TRANSMUTE_INT_TO_NON_ZERO`, suggesting `NonZero::new_unchecked` instead of transmuting an integer into the corresponding `NonZero` wrapper.

## Important APIs/Data Structures
The helper checks source integer types, destination ADTs marked as diagnostic item `NonZero`, and the destination's first generic argument as the wrapped integer type.

## Control Flow
`check` verifies `from_ty` is an int/uint, `to_ty` is `NonZero<from_ty>`, and then emits a suggestion `NonZero::new_unchecked(arg)`. Otherwise it returns `false`.

## Dependencies
Uses rustc middle type pattern matching, diagnostic item lookup, Clippy `Sugg`, and parent lint declaration.

## Integration Points
Called by the central transmute pass. It offers a semantically named unsafe constructor while preserving unsafe preconditions.

## Risks
The suggestion remains unsafe if the value can be zero and has `Unspecified` applicability. It depends on `NonZero` diagnostic item recognition and exact wrapped type equality.

## Test/Build Signals
Tests should cover signed/unsigned integer wrappers, mismatched wrapped types, non-integer sources, zero literal examples, and path/import independence.
