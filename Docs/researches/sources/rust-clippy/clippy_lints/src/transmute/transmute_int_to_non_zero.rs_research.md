# Research: sources/rust-clippy/clippy_lints/src/transmute/transmute_int_to_non_zero.rs

## Purpose
Implements the helper for `TRANSMUTE_INT_TO_NON_ZERO`. It detects transmutes from an integer type to the corresponding `NonZero<integer>` wrapper and suggests `NonZero::new_unchecked`.

## Important APIs/Data Structures
The exported `check` matches integer source types and destination ADTs whose definition is the `NonZero` diagnostic item. It compares the wrapper's type parameter with the source integer type.

## Control Flow
If `from_ty` is an integer and `to_ty` is `NonZero<from_ty>`, the helper emits a suggestion `NonZero::new_unchecked(arg)` and returns `true`. Otherwise it returns `false`.

## Dependencies
It depends on rustc ADT/type-kind inspection, diagnostic item `NonZero`, Clippy `Sugg`, and parent lint registration.

## Integration Points
It runs under the parent `Transmute` pass and contributes to the transmute-specific short-circuit chain. It names the diagnostic item symbolically in the message and suggestion.

## Risks
`new_unchecked` preserves the unsafe contract and still requires the caller to prove nonzero input, so the suggestion is not a safety fix. Applicability is unspecified.

## Test/Build Signals
No inline tests are present. UI tests should cover each integer wrapper family, mismatched integer widths, non-`NonZero` destination types, and suggestion formatting.
