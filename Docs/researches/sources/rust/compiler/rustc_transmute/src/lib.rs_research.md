# Research: sources/rust/compiler/rustc_transmute/src/lib.rs

## Purpose
This is the crate root for transmutability analysis. It defines public assumption flags, answer/condition/reason enums, and rustc-facing entry points when compiled with the `rustc` feature.

## Important APIs/Data Structures
`Assume` toggles whether alignment, lifetimes, safety, and validity are assumed by the caller. `Answer` is `Yes`, `No(Reason)`, or `If(Condition)`. `Condition` models follow-up obligations such as nested transmutability, outlives, immutability, and boolean combinations. `Reason` enumerates rejection causes.

## Control Flow
In pure mode the crate exposes layout and internal maybe-transmutable modules. With `feature = "rustc"`, `TransmuteTypeEnv::is_transmutable` wraps `MaybeTransmutableQuery<Ty, TyCtxt>`, and `Assume::from_const` decodes the `TransmuteOpts` lang item constant into flags.

## Dependencies
The crate depends on `rustc_data_structures` map/set aliases and conditionally on rustc HIR, middle, span, and ABI crates for compiler integration.

## Integration Points
Rustc can construct `TransmuteTypeEnv` with a `TyCtxt` and call `is_transmutable` for type-level transmute checks. The exported `Answer`, `Condition`, and `Reason` shape diagnostics and solver obligations for callers.

## Risks
`Assume::from_const` must match the lang item field names exactly. The rejection reason granularity is part of diagnostics and control flow; changing variants affects callers that interpret why a transmutation failed.

## Test/Build Signals
`maybe_transmutable/tests.rs` validates many `Answer` and `Reason` combinations. Feature-enabled builds validate `TransmuteTypeEnv` and lang-item decoding.
