# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/cast_possible_wrap.rs

## Purpose
This file implements `CAST_POSSIBLE_WRAP`, warning on unsigned-to-signed casts where equal-sized representations can reinterpret high-bit values as negative.

## Important APIs/data structures
It defines `ALLOWED_POINTER_SIZES` and `EmitState` to distinguish no lint, always lint, and target-pointer-size-dependent lint. `check` uses shared `int_ty_to_nbits` and optional signedness-cast suggestions.

## Control flow
The check first requires both types to be integral, source unsigned, and target signed. It then compares whether the types have fixed or pointer-dependent sizes. Equal-size fixed casts always lint; casts involving `usize`/`isize` lint only on possible pointer widths. Diagnostics optionally suggest `cast_signed()` or `cast_unsigned()` when the MSRV supports integer sign-cast methods.

## Dependencies
It depends on rustc type predicates, data layout through shared utils, Clippy MSRV constants, `Sugg`, and diagnostics.

## Integration points
`casts/mod.rs` calls it after confirming both source and target are numeric. It shares suggestion logic with `cast_sign_loss` through `utils::is_signedness_cast`.

## Risks
Target-dependent integer sizes can make warnings conditional; the diagnostic text must clearly say when a pointer-size target matters. The sign-cast method suggestion is only appropriate when the cast is intentional, so applicability is maybe-incorrect.

## Test/build signals
Tests should cover fixed-width equal sizes, unequal sizes, `usize` to signed types, unsigned fixed to `isize`, 16-bit pointer notes, and MSRV-gated suggestions.
