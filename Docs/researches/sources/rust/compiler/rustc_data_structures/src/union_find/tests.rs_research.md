# Research: sources/rust/compiler/rustc_data_structures/src/union_find/tests.rs

## Purpose

This file tests the basic disjoint-set behavior of `UnionFind`.

## Important APIs/Data Structures

The tests use `UnionFind::<u32>::new`, `find`, and `unify` over a ten-key dense universe.

## Control Flow

`empty` verifies that initialized keys are roots of their own sets. `transitive` performs two independent unifications, checks equality and inequality of roots, then unifies the two sets through an existing member and confirms transitive equivalence while untouched keys remain singleton roots.

## Dependencies

The module imports `super::UnionFind` and uses the standard test harness.

## Integration Points

The tests run as part of the `rustc_data_structures` crate test suite and protect the simple union-find utility used by other compiler analyses.

## Risks

The tests do not inspect rank behavior, path compression internals, or `snapshot`. They also skip key zero in the initial loop, though later checks cover some unrelated keys.

## Test/Build Signals

Passing tests signal that root discovery and transitive merging work for representative dense keys.
