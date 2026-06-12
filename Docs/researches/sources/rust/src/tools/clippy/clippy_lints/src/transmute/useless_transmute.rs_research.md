# Research: sources/rust/src/tools/clippy/clippy_lints/src/transmute/useless_transmute.rs

## Purpose
Detects transmutes that do not add value, especially transmuting a type to itself or converting a reference to a raw pointer where casts are clearer.

## Important APIs/Data Structures
The API is `check(cx, e, from_ty, to_ty, arg) -> bool`. It uses rustc `TyKind`, `TypeVisitableExt`, and Clippy suggestion helpers.

## Control Flow
The function lints identical non-erased types directly. For reference-to-raw-pointer conversions it emits a suggestion when region erasure does not make the suggestion unreliable. Integer-to-pointer transmutes return `true` without linting because rustc owns that diagnostic.

## Dependencies
Depends on `USELESS_TRANSMUTE`, rustc type structure, and source snippets via `Sugg::hir_opt`.

## Integration Points
Part of the ordered transmute subcheck pipeline. Returning `true` can mean either this lint emitted or an upstream rustc lint should handle the case.

## Risks
Lifetime-erased types and mutability/type changes can make suggestions tricky, so the code avoids machine-applicable claims and skips some cases.

## Test/Build Signals
Tests should exercise same-type transmutes, reference-to-pointer casts with same/different pointee mutability, erased-region references, and integer-to-pointer cases delegated to rustc.
