# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/unimplemented_trait.rs

## Purpose
This handler reports unsatisfied trait bounds.

## Important APIs/data structures
It consumes `hir::UnimplementedTrait<'db>`, uses `HirDisplay` for trait predicates, and emits rustc hard error `E0277` at `d.span`.

## Control flow
The handler formats the direct trait predicate. If `root_trait_predicate` exists and differs from the immediate predicate, it adds a second `required by the bound ...` line to show the higher-level obligation.

## Dependencies
The handler depends on upstream trait solving diagnostics and HIR predicate display. It has no local fix generation.

## Integration points
It produces rustc-compatible trait-bound errors in the IDE and can explain nested obligations such as array impls requiring element trait impls.

## Risks
Predicate display quality is critical for usability. There is no quick fix, because satisfying a trait bound may require implementing a trait, changing a type, or adding constraints.

## Test/build signals
Tests cover a simple unsatisfied bound, nested/root obligation reporting for arrays, and an async-closure case that should not trigger.
