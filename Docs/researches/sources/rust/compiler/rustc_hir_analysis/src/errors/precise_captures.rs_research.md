# Research: sources/rust/compiler/rustc_hir_analysis/src/errors/precise_captures.rs

## Purpose
`errors/precise_captures.rs` defines structured diagnostics for `impl Trait` precise capture lists written with `use<...>`. These diagnostics report omitted required captures, invalid capture entries, duplicate captures, invalid `Self` captures, and ordering violations between lifetime and non-lifetime parameters.

## Important APIs/Data Structures
- `ParamNotCaptured` reports that all type or const parameters in scope must currently be mentioned in `use<...>`.
- `SelfTyNotCaptured` reports that the trait `Self` type must be included in precise captures.
- `LifetimeNotCaptured` reports an explicitly captured lifetime dependency missing from a `use<...>` list.
- `LifetimeImplicitlyCaptured` reports trait-origin lifetimes implicitly captured outside the explicit list.
- `BadPreciseCapture` reports entries whose HIR kind does not match the expected lifetime/type/const parameter category.
- `PreciseCaptureSelfAlias` reports `Self` in contexts where it is an alias rather than a generic argument and uses error code E0799.
- `DuplicatePreciseCapture` reports repeated capture entries.
- `LifetimesMustBeFirst` enforces the ordering rule that lifetime captures precede non-lifetime captures.

## Control Flow
This file is declarative. Each struct derives `Diagnostic` and maps fields to primary spans, labels, notes, and diagnostic arguments. The analysis logic that detects these cases lives in visitors such as `resolve_bound_vars.rs`; that code constructs these diagnostics and emits them through the diagnostic context.

## Dependencies
- Uses `rustc_macros::Diagnostic` and `rustc_errors::E0799`.
- Uses `rustc_span::{Span, Symbol}` for diagnostic locations and parameter names.
- Reexported by `errors.rs`, making the diagnostics available as `crate::errors::*`.
- Closely tied to HIR precise capture entries and opaque capture semantics handled by `resolve_bound_vars.rs`.

## Integration Points
- `resolve_bound_vars.rs` emits `BadPreciseCapture` and `PreciseCaptureSelfAlias` while visiting precise capture arguments.
- Other opaque capture validation code can emit the omitted, duplicate, and ordering diagnostics when comparing `use<...>` entries to actual captures.
- UI diagnostics must align with the current language rule that all relevant parameters are required in precise capture lists.

## Risks
- The precise capture feature is semantically sensitive; messages saying "currently" encode an implementation limitation and may need updates if capture rules become more permissive.
- `Self` may be a type parameter or an alias depending on context, so spans and wording must make that distinction clear.
- Ordering diagnostics depend on the parser/HIR preserving enough span information to point at the lifetime and the earlier non-lifetime entry.
- Any change to capture list grammar can require new diagnostics or altered `BadPreciseCapture` categories.

## Test/Build Signals
- UI tests for `impl Trait use<...>` should cover missing type, const, lifetime, and `Self` captures.
- Negative tests should cover invalid entries such as `'static`, `'_`, inferred lifetimes, aliases of `Self`, duplicates, and lifetimes listed after non-lifetimes.
- Build tests catch mismatches between diagnostic attribute fields and struct definitions.
