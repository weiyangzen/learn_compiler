# Research: sources/rust/compiler/rustc_trait_selection/src/error_reporting/infer/nice_region_error/trait_impl_difference.rs

## Purpose

This file reports lifetime-related mismatches where an impl item does not conform to the corresponding trait item signature. It turns a region conflict from impl/trait comparison into a diagnostic that prints the expected and found polymorphic function signatures with highlighted anonymous lifetimes, plus targeted help around type parameters and elided lifetimes in paths.

## Important APIs/data structures

- `NiceRegionError::try_report_impl_not_conforming_to_trait` recognizes matching `SubSupConflict` origins from `CompareImplItem`.
- `emit_err` constructs the `TraitImplDiff` diagnostic.
- `HighlightBuilder` assigns numeric highlights to up to three unnamed regions in a `PolyFnSig`.
- `TypeParamSpanVisitor` walks the trait item HIR to collect spans for type parameters and elided lifetime paths.
- `ElidedLifetimeInPath` records the path span, identifier, and expanded shorthand such as `Foo<'_, T>`.

## Control flow

The reporter requires both sub and sup origins to be subtype traces, the subtype cause to be `CompareImplItem`, equal value pairs on both traces, and `ValuePairs::PolySigs`. It then calls `emit_err` with the variable-origin span, expected and found signatures, and trait item `DefId`. `emit_err` highlights unnamed regions in both signatures, visits the trait method declaration to find type parameter spans and implicit path lifetimes, creates `TraitImplDiff`, then adds a bounded number of notes explaining path lifetime elision. The note limit is lifted under verbose compiler output.

## Dependencies

This file depends on `placeholder_error::Highlighted` for formatted type printing, HIR visitors, associated item metadata, `RegionHighlightMode`, `ValuePairs::PolySigs`, and structured diagnostics `TraitImplDiff` and `ConsiderBorrowingParamHelp`.

## Integration points

`nice_region_error/mod.rs` calls this reporter before anonymous-lifetime and static-impl-trait reporters, making it the preferred diagnostic for impl-versus-trait signature lifetime mismatches. It integrates with HIR by mapping the trait item `DefId` back to the original function declaration for span help.

## Risks

Only the exact `SubSupConflict` shape with equal `ValuePairs::PolySigs` is handled. Highlighting only the first three unnamed regions keeps diagnostics readable but may hide details in complex signatures. The path elision shorthand is reconstructed from snippets, so macro-generated or unavailable source snippets can produce less precise notes. The visitor skips walking through reference wrapper types when collecting type parameter spans to avoid bad borrow suggestions, which may miss some edge cases.

## Test/build signals

Tests should include impl methods with lifetime mismatches, elided lifetimes in type paths, type parameters that may need borrowing, verbose versus non-verbose note limits, and signatures with more than three unnamed lifetimes. Build signals include successful use of `TypeVisitor` over `PolyFnSig` and stable structured diagnostic fields for `TraitImplDiff`.
