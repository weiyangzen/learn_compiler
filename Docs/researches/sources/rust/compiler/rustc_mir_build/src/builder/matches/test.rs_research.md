# Research: sources/rust/compiler/rustc_mir_build/src/builder/matches/test.rs

## Purpose
`matches/test.rs` turns simplified match-pair cases into concrete MIR tests. It chooses the test kind needed for a pattern component and emits MIR terminators, calls, comparisons, and temporaries that branch to the correct match-tree outcome blocks.

## Important APIs/Data Structures
- `Builder::pick_test_for_match_pair()` maps `TestableCase` to a `Test` containing a `TestKind`.
- `Builder::perform_test()` emits MIR for a selected `Test` and a map from `TestBranch` outcomes to target blocks.
- `Builder::call_deref()` emits a call to `Deref::deref` or `DerefMut::deref_mut` for deref patterns.
- `Builder::compare()` lowers primitive comparisons into a boolean temporary followed by an `if` terminator.
- `Builder::string_compare()` emits a `<str as PartialEq>::eq` call for string-pattern equality.
- `trait_method()` resolves known trait methods and returns a zero-sized `Const` function operand.
- Consumed match data includes `MatchPairTree`, `PatConstKind`, `SliceLenOp`, `Test`, `TestBranch`, `TestKind`, and `TestableCase`.

## Control Flow
`pick_test_for_match_pair()` inspects the already-simplified `testable_case`: variants become discriminant switches, bool constants become `if`, integer and char constants become `SwitchInt`, strings become string equality calls, floats and other scalar constants become scalar equality, ranges become range tests, slice patterns become length tests, deref patterns become deref calls, and never patterns become unreachable tests.

`perform_test()` computes a helper closure that maps a `TestBranch` to its target block or to the provided `otherwise_block`. Each `TestKind` then emits a different MIR shape. Enum variants assign `Discriminant(place)` to a temporary and terminate with `SwitchInt`. Integer and char constants switch directly on the place. Bool tests use `TerminatorKind::if_`. String tests create `&str` operands and call `PartialEq::eq`. Scalar equality may transmute pattern-typed values to the base scalar type before comparing. Range tests emit lower-bound and upper-bound comparisons with an intermediate block when both bounds are finite. Slice tests compute length, materialize the expected `usize`, and compare. Deref tests call the selected deref method and continue at the success block. Never tests fake-read the place and terminate unreachable.

## Dependencies
- MIR building primitives from `rustc_middle::mir`, including `Rvalue`, `TerminatorKind`, `SwitchTargets`, `Operand`, `ConstOperand`, and `UnwindAction`.
- Type utilities from `rustc_middle::ty`, including `Ty`, `Const`, `Value`, generic arguments, and integer/char bit conversion.
- Language items `Deref`, `DerefMut`, and `PartialEq`.
- `matches/mod.rs` definitions for match tests and branches.
- Utility support from `matches/util.rs` for reference-pattern borrow kinds.
- Builder helpers from `misc.rs` and other builder modules: `temp`, `literal_operand`, `push_usize`, `len_of_slice_or_array`, `cfg.push_assign`, and `cfg.terminate`.

## Integration Points
- Called by `Builder::pick_test()` and `Builder::test_candidates()` in `matches/mod.rs`.
- Receives `target_blocks` produced by bucket partitioning and emits the branch structure that enters each lowered subtree.
- Uses `trait_method()` to integrate high-level pattern semantics with lang-item method calls for strings and deref patterns.
- Shares span handling with coverage and diagnostics by terminating with `match_start_span`, `scrutinee_span`, or the test span depending on the operation.
- Relies on `otherwise_block` as the backtracking continuation when no explicit branch target matches.

## Risks
- Switch targets must use the same integer encoding as pattern constants; incorrect bit extraction changes which arm runs.
- String matching depends on the correctness and availability of the `PartialEq` implementation for `str`.
- Range lowering must handle infinite bounds and inclusive versus exclusive ends exactly.
- Pattern-typed scalar constants require transmutation before equality; missing this case would compare incompatible MIR types.
- Deref tests introduce calls and unwind behavior, so they must use the correct lang item, receiver borrow kind, and destination temporary.
- Never tests currently only fake-read initialization before `Unreachable`; validity checking is called out as incomplete in the source.

## Test/Build Signals
- Compile-time signals include malformed `SwitchInt` targets, missing lang items, type mismatches in comparison operands, or invalid call terminators.
- Match tests should cover enum variants, bools, integer and char constants, strings, floats, scalar constants, ranges, fixed and variable slice lengths, deref patterns, and never patterns.
- MIR validation and later borrow checking should catch missing terminators, incorrect destinations, or temporaries with invalid types.
