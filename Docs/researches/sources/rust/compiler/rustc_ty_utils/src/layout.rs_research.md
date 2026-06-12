# Research: sources/rust/compiler/rustc_ty_utils/src/layout.rs

## Purpose

`layout.rs` implements the `layout_of` query for Rust types. It normalizes a type in a typing environment, computes its ABI layout through `rustc_abi`, maps layout-calculator failures to compiler layout errors, records optional type-size diagnostics, and runs layout invariant checks.

## Important APIs and Data Structures

- `provide` installs `layout_of`.
- `layout_of` normalizes and caches layouts for `PseudoCanonicalInput<Ty<'tcx>>`.
- `layout_of_uncached` contains the type-kind-specific layout algorithm.
- `extract_const_value`, `map_error`, and `error` translate constants and calculator errors into `LayoutError`.
- `record_layout_for_printing`, `variant_info_for_adt`, and `variant_info_for_coroutine` feed `-Zprint-type-sizes`.
- Important layout types include `LayoutCx`, `TyAndLayout`, `LayoutData`, `Scalar`, `BackendRepr`, `FieldsShape`, `Variants`, `TagEncoding`, `ReprOptions`, and `VariantInfo`.

## Control Flow

`layout_of` converts the typing environment to post-analysis-normalized form, tries to normalize the input type while erasing regions, recursively re-enters the query for the normalized type, then calls `layout_of_uncached`. The uncached path rejects types referencing errors, establishes helpers for scalars and univariant aggregates, and matches on `TyKind`.

The type match handles pattern-type valid ranges, scalar primitives, function pointers, never, thin and wide pointers, arrays/slices/str, unit-like dynamic/foreign/fn-def types, coroutine layouts, closure and coroutine-closure captures, tuples, scalable vectors, SIMD vectors, ADTs, unsafe binders, generic params/placeholders, and rigid aliases. ADTs are decomposed into variant field layouts, then passed to `layout_of_union` or `layout_of_struct_or_enum`, with special handling for `UnsafeCell`, `UnsafePinned`, maybe-unsized struct tails, enum discriminants, and debug checks that unsizing does not reorder fields.

## Dependencies

The module depends on `rustc_abi` layout calculators and ABI data types, `TyCtxt` type queries, normalization and const-value APIs, coroutine layout queries, language items for pointer metadata, HIR attributes for SIMD lane limits, session code-stats recording, and the sibling `layout::invariant` module.

## Integration Points

`layout_of` is a core compiler query used by codegen, const evaluation, validity checking, MIR transformations, diagnostics, transmute checks, and any component needing size, alignment, fields, ABI representation, or niche information.

## Risks

Layout computation is correctness-critical for ABI and memory safety. Generic constants can produce `TooGeneric` or `Unknown` results if normalization/evaluation is incomplete. Pattern-type range manipulation must avoid wraparound errors. Wide-pointer metadata normalization has fallback diagnostics for unsized tails. SIMD and scalable vector validation depends on typeck catching most invalid definitions but still handles generic cases. Maybe-unsized ADT layout must preserve prefix field offsets under unsizing.

## Test and Build Signals

Signals include passing `rustc_abi`-sensitive UI tests, layout tests for huge enums, trivial bounds, pattern types, SIMD vectors, `repr` combinations, DST tails, closures/coroutines, and `-Zprint-type-sizes`. Debug builds should pass `invariant::layout_sanity_check` without ABI, size, variant, or niche consistency failures.
