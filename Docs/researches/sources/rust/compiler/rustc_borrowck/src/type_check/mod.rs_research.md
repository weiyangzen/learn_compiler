# Research: sources/rust/compiler/rustc_borrowck/src/type_check/mod.rs

## Purpose

This file is the main MIR type-checking pass used by borrow checking. It revisits already type-checked MIR to assert MIR well-formedness, normalize and relate MIR types, collect region constraints for NLL, collect liveness constraints, process user type annotations, and prepare results for region inference and closure requirement propagation.

## Important APIs and Data Structures

- `type_check` is the crate-level entry point. It constructs `MirTypeckRegionConstraints`, creates free-region relations, builds a `TypeChecker`, visits the MIR body, runs liveness, and returns `MirTypeckResults`.
- `TypeChecker` is the MIR visitor state. It carries the root borrow-check context, inference context, current body/promoteds, user annotations, universal region data, Polonius tables/facts, borrow set, mutable constraints, deferred closure requirements, and optional Polonius-next context.
- `MirTypeckResults` packages constraints, universal-region relations, region-bound pairs, known type-outlives obligations, deferred closure requirements, and Polonius context.
- `MirTypeckRegionConstraints` stores placeholder-region mappings, liveness values, outlives constraints, universe causes, and type tests.
- `Locations` models whether a constraint must hold everywhere (`All`) or at a specific MIR `Location` (`Single`).
- `InstantiateOpaqueType` is a `TypeOp` used to instantiate opaque types directly in the main inference context while scraping resulting region constraints.

## Control Flow

`type_check` initializes constraint storage, calls `free_region_relations::create`, asserts no incoming region obligations or assumptions remain, optionally creates a Polonius context, and constructs `TypeChecker`. The visitor checks user annotations, local declarations, statements, terminators, rvalues, operands, constants, places, and projection elements. It then equates normalized inputs and outputs, checks signature annotations, invokes `liveness::generate`, optionally converts solver assumptions on binders, clears constraints if an error region was encountered, and returns accumulated results.

Statement checking focuses on assignments and ascriptions: it normalizes place and rvalue types, relates them with diagnostic categories, proves `Sized` where required, and validates rvalue user annotations. Terminator checking validates calls, tail calls, switch discriminants, asserts, yields, cleanup edges, call destination/input types, and late-bound call-site region liveness. Rvalue and operand checks cover aggregates, casts, repeats, references/reborrows, promoted constants, inline consts, static pointers, function definitions, `Copy` requirements, aggregate predicates, closure bounds, and reborrow constraints.

## Dependencies

This file depends broadly on rustc MIR, HIR, inference, trait selection, type operation, span, dataflow, and diagnostic APIs. Important sibling modules include `canonical`, `constraint_conversion`, `free_region_relations`, `input_output`, `liveness`, and `relate_tys`. It also integrates with borrow-check data such as `BorrowSet`, `PoloniusFacts`, `PoloniusLocationTable`, `UniversalRegions`, `DeferredClosureRequirements`, and `path_utils`.

## Integration Points

The pass is called by the borrow-check pipeline after MIR and move data are available. Its output feeds NLL region inference, Polonius-next constraint generation, closure requirement checking, and diagnostics. It delegates type relation to `relate_tys.rs`, liveness to `type_check/liveness`, free-region setup to `free_region_relations`, and predicate/normalization work to helper modules. It also maps promoted MIR constraints back to the parent MIR location when checking promoted constants.

## Risks

This file assumes HIR type checking already succeeded, so many failures become delayed bugs rather than normal diagnostics. Constraint locations and categories are correctness-sensitive because they influence both region solving and diagnostic quality. Promoted MIR checking swaps constraint stores temporarily; mistakes can leak wrong locations or Polonius facts. Opaque type instantiation intentionally mutates the main inference context, which is powerful but delicate. The visitor has many feature-dependent and MIR-phase-dependent assumptions, including unsized function parameters, cleanup consistency, raw pointer aggregate rejection, special SIMD intrinsic constants, and reborrow handling.

## Test and Build Signals

Build signals are normal compiler builds of `rustc_borrowck`. Behavioral coverage should come from UI and MIR tests for borrow checking, region errors, user type ascriptions, promoted constants, closures/coroutines, reborrows, opaque types, cleanup CFG validation, calls, casts, unsized rvalues, and Polonius modes. There are no local unit tests in this file, so regressions are detected primarily through compiler test suites and MIR validation failures.
