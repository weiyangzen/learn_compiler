# Research: sources/rust/compiler/rustc_mir_build/src/builder/matches/util.rs

## Purpose
`matches/util.rs` contains support routines for match lowering that are not part of the core decision-tree algorithm: false-edge emission, match-guard fake-borrow collection, and borrow-kind selection for `ref` pattern bindings.

## Important APIs/Data Structures
- `Builder::false_edges()` emits a `FalseEdge` terminator from a block to a real target and an imaginary target, or simplifies to `Goto` when both targets are identical.
- `collect_fake_borrows()` scans match candidates and creates fake-borrow locals for places that must remain stable across match guards.
- `FakeBorrowCollector` tracks the builder, scrutinee base, and an `FxIndexMap<Place, FakeBorrowKind>` that keeps the strongest required fake borrow per place.
- `fake_borrow()`, `fake_borrow_deref_prefixes()`, `visit_candidate()`, `visit_flat_pat()`, `visit_match_pair()`, and `visit_binding()` implement recursive fake-borrow discovery.
- `ref_pat_borrow_kind()` maps pattern mutability to MIR `BorrowKind`.

## Control Flow
`collect_fake_borrows()` exits immediately if no candidate has a guard. Otherwise it constructs a `FakeBorrowCollector`, visits each candidate, and then creates one immutable-reference local per collected place. Each local is marked with `LocalInfo::FakeBorrow`, and the function returns `(matched_place, temp_local, fake_borrow_kind)` tuples for guard lowering to assign later.

The collector visits direct pattern bindings and match pairs. Ordinary tested places receive shallow fake borrows, and their dereference prefixes are also tracked. Deref-pattern match pairs receive deep fake borrows because guard mutation through the dereferenced owner could otherwise change later deref-pattern results. Or-patterns recurse through their flat alternatives. Bindings only fake-borrow deref prefixes and skip places whose base is a deref-pattern temporary rather than the original scrutinee local.

`false_edges()` is used after the real match tree is built to add borrow-checker-visible imaginary control flow. It keeps the MIR simpler by emitting a normal `Goto` when the imaginary and real destinations match.

## Dependencies
- MIR types and terminators from `rustc_middle::mir`, especially `BasicBlock`, `TerminatorKind::FalseEdge`, `FakeBorrowKind`, `LocalDecl`, `LocalInfo`, `BorrowKind`, and place projections.
- Type construction from `rustc_middle::ty::Ty` for fake-borrow reference locals.
- `PlaceBase` from expression place lowering to distinguish original scrutinee locals from deref-pattern temporaries.
- Match internals from `matches/mod.rs`: `Candidate`, `FlatPat`, `MatchPairTree`, `Binding`, and `TestableCase`.
- `FxIndexMap` for deterministic place-to-borrow-kind collection.

## Integration Points
- `lower_match_tree()` calls `collect_fake_borrows()` before decision-tree lowering and stores the result in `BuiltMatchTree`.
- `bind_and_guard_matched_candidate()` later assigns the fake-borrow references and emits fake reads after guard evaluation.
- `lower_match_tree()` uses `false_edges()` to connect each candidate and guarded otherwise path to the next candidate start for borrow checking.
- `ref_pat_borrow_kind()` is shared by guard binding and arm-body binding code, and by deref-test setup in `matches/test.rs`.

## Risks
- Fake-borrow collection is deliberately conservative but targeted. Missing a tested place, bound deref prefix, or deref-pattern deep borrow can make guards able to mutate values that later tests assume are stable.
- Over-borrowing can reject valid code, especially for projections not actually matched or bound.
- Fake borrows may refer to inactive variants, so they are intended for borrow checking and later removal; emitting real runtime reads here would be incorrect.
- Borrow-kind strength ordering matters because `Deep` must dominate `Shallow` for the same place.
- Skipping deref-pattern temporaries relies on correctly comparing the binding source local with the scrutinee base.

## Test/Build Signals
- Compiler tests should exercise guarded matches that mutate scrutinee prefixes, deref patterns, nested options/enums, or-patterns with guards, and bindings behind dereferences.
- Borrow-checker regressions are the primary signal: accepted unsound guard mutation or rejected valid independent-field mutation.
- MIR validation should catch malformed `FalseEdge` terminators or fake-borrow locals with invalid types.
