# Research: sources/rust/compiler/rustc_mir_build/src/builder/matches/match_pair.rs

## Purpose

`match_pair.rs` decomposes THIR patterns into `MatchPairTree` nodes. Each node associates a place with a refutable testable case and recursively records subpairs for the pattern parts that become relevant after the test succeeds.

## Important APIs and Data Structures

- `prefix_slice_suffix` builds projected subplaces for array and slice prefix, rest, and suffix subpatterns.
- `MatchPairTree::for_pattern` recursively converts a `Pat` into match-pair nodes and extra binding/ascription data.
- It uses `PlaceBuilder`, `PlaceBase`, `TestableCase`, `FlatPat`, `PatternExtraData`, `PatConstKind`, `SliceLenOp`, and binding/ascription records from the matches module.
- Pattern kinds handled include wild/missing/error, or, range, constant, binding, array, slice, variant, leaf, pinned and unpinned deref, deref patterns, guard, and never.

## Control Flow

The function starts by resolving upvar places when possible and may add an opaque cast projection for opaque local types. It records type ascriptions against the resolved place. Irrefutable or structural patterns recurse into subpatterns and push only refutable descendants. Refutable patterns create a `TestableCase` and are pushed as `MatchPairTree` nodes with collected subpairs.

Array and slice patterns use `prefix_slice_suffix` to project constant indexes and subslices. Variant patterns downcast before projecting fields and only test the variant when the ADT is refutable or non-exhaustive. Bindings first recurse into subpatterns, then record the binding so `x @ P` establishes subpattern bindings before the outer binding. Deref-patterns with borrow mode create a temporary whose deref is matched and add a deref test case.

## Dependencies

This file depends on THIR patterns, MIR projection elements, type metadata, `PlaceBuilder` from `as_place.rs`, match data types, and builder services for temporaries, upvar resolution, diagnostics, and type context queries.

## Integration Points

The output match-pair trees feed candidate construction and later candidate bucketing in `buckets.rs`. Extra binding and ascription data is consumed by match arm lowering. Upvar and opaque-cast handling connects pattern lowering to closure capture resolution and place type normalization.

## Risks

Pattern decomposition must stay synchronized with closure capture analysis: every place used for a refutable test must be captured when matching inside closures. Array length evaluation can fail for erroneous programs and is handled with a delayed bug while ignoring subpatterns. Slice suffix projections differ for arrays and slices and are easy to get wrong. Binding order for `x @ P` matters for borrow checking.

## Test/Build Signals

Signals include pattern tests for arrays, slices with and without `..`, suffix indexing, variants and non-exhaustive enums, structs/tuples, `x @ subpattern`, or-patterns with bindings, constants by type class, ranges, pinned deref, deref patterns with borrow temporaries, opaque types, closure-captured match places, and never patterns.
