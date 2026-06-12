# Research: sources/rust/compiler/rustc_middle/src/hir/nested_filter.rs

## Purpose

This file defines common HIR visitor nested-filter modes backed by `TyCtxt`. These modes control whether intravisit traversal enters nested item-like owners and/or intra-owner nested bodies.

## Important APIs and Data Structures

- `OnlyBodies`: implements `NestedFilter<'tcx>` with `INTER = false` and `INTRA = true`.
- `All`: implements `NestedFilter<'tcx>` with `INTER = true` and `INTRA = true`.
- Both modes set `type MaybeTyCtxt = TyCtxt<'tcx>`.

`OnlyBodies` is documented as the common mode for using item-like iteration as an outer loop and visiting bodies within each item. `All` is the uncommon full lexical-context traversal mode.

## Control Flow

There is no executable algorithm beyond trait constants. HIR visitor implementations choose one of these types as `type NestedFilter`, and the intravisit framework uses the constants to decide whether to cross inter-owner and intra-owner boundaries.

## Dependencies

The file depends on `rustc_hir::intravisit::nested_filter::NestedFilter` and `TyCtxt`.

## Integration Points

`hir/map.rs` uses `nested_filter::All` for `ItemCollector` so crate/module item collection sees nested item-like and body constructs. Other HIR visitors across rustc can use `OnlyBodies` to avoid recursively visiting nested item-like owners when an outer item loop already handles them.

## Risks

Choosing the wrong filter can double-visit items, miss nested bodies, or lose lexical-context-sensitive traversal. Since the types encode traversal policy with constants, behavior changes are compile-wide for visitors that name these filters.

## Test and Build Signals

Visitor-based pass tests and HIR traversal-sensitive diagnostics are the main signals. Item collection counts and nested closure/inline-const handling indirectly validate `All`; pass-specific tests validate `OnlyBodies` usage.
