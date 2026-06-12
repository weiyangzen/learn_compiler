# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/cast_lossless.rs

## Purpose
This file implements `CAST_LOSSLESS`, suggesting `From` or `Into` for casts that are known to be infallible and lossless.

## Important APIs/data structures
`check` receives cast source expression, resolved source and target types, the HIR target type, and MSRV. `should_lint` encodes width and type-family rules. Suggestions use `Sugg`, source hygiene walking, and `TyKind` matching.

## Control flow
The checker first rejects const contexts, unsupported conversions, pointer-sized integers, signed-to-unsigned integer conversions, and macro cases where the target type comes from macro input. It then emits a diagnostic explaining that `as` can become silently lossy and suggests `T::from(x)`, `<T>::from(x)`, or `x.into()` for inferred target syntax.

## Dependencies
It depends on shared cast utilities for integer widths, Clippy MSRV constants, rustc type predicates, source hygiene, and snippet construction.

## Integration points
`casts/mod.rs` calls it for casts whose target is numeric, even when the source is not numeric, after truncation/wrap/sign/precision checks.

## Risks
The lint must avoid const contexts because `From` may be unavailable there, target-dependent integer sizes, and macro-generated target types. Generic or path-qualified target types require careful suggestion formatting.

## Test/build signals
Tests should cover integer widening, bool-to-int with MSRV, float widening, int-to-float, inferred target casts, const/static contexts, macro inputs, and generic target paths.
