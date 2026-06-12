# Research: sources/rust/compiler/rustc_middle/src/ty/elaborate_impl.rs

## Purpose
This file implements `rustc_type_ir::elaborate::Elaboratable` for rustc_middle predicate and clause carrier types. It lets generic elaboration code derive child obligations while preserving the caller's preferred wrapper shape.

## Important APIs/Data Structures
- `Elaboratable<TyCtxt<'tcx>> for ty::Clause<'tcx>` exposes the clause as a predicate and returns child clauses directly.
- `Elaboratable<TyCtxt<'tcx>> for ty::Predicate<'tcx>` converts child clauses back to predicates.
- Tuple implementations for `(ty::Predicate<'tcx>, Span)` and `(ty::Clause<'tcx>, Span)` retain the original span when producing child obligations.
- `child_with_derived_cause` is implemented but currently ignores the derived-cause inputs and behaves like `child`.

## Control Flow
The generic elaboration engine asks an item for its predicate via `predicate()`, then calls `child` or `child_with_derived_cause` for implied or elaborated clauses. Each implementation performs the minimal conversion needed: clause to predicate, predicate to clause-as-predicate, and tuple span preservation.

## Dependencies
The file depends on `rustc_type_ir::elaborate::Elaboratable`, `rustc_span::Span`, and rustc_middle `ty` predicate/clause types.

## Integration Points
Trait and where-clause elaboration code can operate over bare predicates, bare clauses, or span-carrying pairs without custom adapters. The span-carrying variants integrate with diagnostics and obligation causes that need source locations.

## Risks
Because `child_with_derived_cause` ignores the supplied derived span, parent trait predicate, and index, callers expecting richer cause propagation will not get it from these wrappers. Span-preserving tuple implementations intentionally keep the original span for children, which may be less precise but stable.

## Test/Build Signals
Trait elaboration, supertrait expansion, implied-bound tests, and diagnostics for derived obligations are the relevant signals. Build failures would usually come from changes to the `Elaboratable` trait signature or predicate/clause conversion APIs.
