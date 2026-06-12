# Research: sources/rust/compiler/rustc_hir_analysis/src/outlives/utils.rs

## Purpose

This utility module defines the shared representation for inferred outlives requirements and the logic that decomposes outlives predicates into header predicates that can be named on an item.

## Important APIs and Data Structures

- `RequiredPredicates<'tcx>` is an `FxIndexMap<ty::ArgOutlivesPredicate<'tcx>, Span>`.
- `insert_outlives_predicate(tcx, arg, outlived_region, span, required_predicates)` is the central insertion/decomposition function.
- Private `is_free_region(region)` decides whether a region is eligible to appear in inferred item predicates.

## Control Flow

`insert_outlives_predicate` first rejects non-free outlived regions. For type arguments, it calls `push_outlives_components` and recursively handles region components, inserts type-parameter components, inserts alias components as alias-type outlives predicates, ignores escaping aliases, rejects placeholders with a span bug, and bugs on unresolved inference variables. For lifetime arguments, it inserts `'a: 'b` only when the source lifetime is also free. Const arguments are ignored.

`is_free_region` accepts early-bound regions, rejects `'static`, late-bound regions, bound regions, and error regions, and bugs on erased, inference, placeholder, or late-param regions that should not appear in this phase.

## Dependencies

The module depends on `rustc_middle::ty::outlives::{push_outlives_components, Component}`, type/region/generic-arg APIs, `FxIndexMap`, `smallvec`, and compiler bug helpers.

## Integration Points

Both `explicit.rs` and `implicit_infer.rs` use this function when converting explicit or inferred requirements. Its output shape is later converted by `outlives::mod.rs` into `CratePredicatesMap` clauses.

## Risks

The decomposition policy is where many subtle lifetime inference decisions live. Ignoring `'static`, escaping aliases, consts, and bound regions is intentional but can surprise callers. New `Component` or `RegionKind` variants require explicit handling. Incorrect insertion spans degrade diagnostics and dump output.

## Test and Build Signals

Tests should cover `&'a T`, nested references, aliases/projections in referenced positions, bound lifetimes in `for` function types, `'static` references, and const generics. Direct signals are inferred outlives dumps and absence of span bugs for valid item types.
