# Research: sources/rust/compiler/rustc_builtin_macros/src/deriving/cmp/partial_ord.rs

## Purpose
Generates builtin `PartialOrd` implementations by producing `partial_cmp` methods that return `Option<Ordering>`.

## Important APIs/Data Structures
- `expand_deriving_partial_ord` builds a `TraitDef` for `cmp::PartialOrd`.
- `cs_partial_cmp` folds field comparisons and combines `Some(Equal)` cases.
- `discr_then_data` controls enum comparison order for codegen efficiency.

## Control Flow
The expander computes the return type `Option<Ordering>` and inspects enum variant fieldfulness to choose whether discriminants should be compared before variant data. The generated method calls `PartialOrd::partial_cmp` for each field. Combined expressions match `Some(Ordering::Equal)` to continue, otherwise returning the current comparison. For selected enum layouts, it rewrites the wildcard arm of the variant match to compare discriminants instead.

## Dependencies
Uses generic derive framework, rustc AST `ExprKind` and `PatKind`, `thin_vec`, and standard paths for `cmp::PartialOrd`, `cmp::Ordering`, and `option::Option`.

## Integration Points
Called by builtin derive dispatch. It shares `Ord`-style folding via `cs_fold` and relies on generic enum matching/discriminant support.

## Risks
Enum comparison order is a performance-sensitive heuristic; incorrect rewriting can change semantics. The diagnostic string in an internal bug path mentions `derive(Ord)`, so tests are better than relying on that message. `Option<Ordering>` construction must stay aligned with library APIs.

## Test/Build Signals
Tests should cover structs, enums with no/dataful variants, variant layout heuristics, `None` propagation, field order, generic bounds, and consistency with derived `Ord` where both apply.
