# Research: sources/rust/compiler/rustc_transmute/src/layout/tree/tests.rs

## Purpose
This file tests `Tree::prune`, especially how definition nodes with safety invariants are removed or cause uninhabited layouts.

## Important APIs/Data Structures
The test-local `Def` enum has `NoSafetyInvariants` and `HasSafetyInvariants`, implementing `super::Def`. Tests use `Tree<Def, !, !>` values and compare against simplified or uninhabited trees.

## Control Flow
The tests construct small sequences containing bytes and definition nodes, call `prune` with a predicate matching safety-invariant definitions, and assert the resulting tree. Cases are grouped into simplification, rejection, and acceptance modules.

## Dependencies
The file depends only on `super::Tree` and the local `Def` implementation. It uses the never type for unused region and type parameters.

## Integration Points
These tests validate the first stage of `MaybeTransmutableQuery<Tree, C>::answer`, where source definitions are removed and destination safety-invariant definitions can prune entire paths.

## Risks
The tests focus on small linear sequences and do not directly cover nested alternatives beyond what broader transmute tests cover. If `prune` simplification invariants change, expected tree shapes must be updated carefully.

## Test/Build Signals
Running the `rustc_transmute` unit tests should execute these cases. Failures indicate that safety pruning semantics or tree simplification changed.
