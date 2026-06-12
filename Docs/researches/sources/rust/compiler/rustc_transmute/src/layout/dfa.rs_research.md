# Research: sources/rust/compiler/rustc_transmute/src/layout/dfa.rs

## Purpose
This file implements a deterministic finite automaton representation of byte/reference layout languages used by transmutability checking.

## Important APIs/Data Structures
`Dfa<R, T>` stores `transitions`, `start`, and `accept` states. `Transitions` contains byte `EdgeSet`s and reference transitions. `State` is a globally unique debug-friendly state id. The nested `edge_set` module stores compact, sorted byte-range runs.

## Control Flow
Constructors build DFAs for unit, byte, reference, and tree layouts. `from_tree` recursively translates bytes, refs, alternatives, and sequences, rejecting uninhabited alternatives. `concat` rewires the second DFA's start to the first accept. `union` constructs a lazy product automaton, mapping accepting pairs to one accept state. The public `union` iterator merges sorted byte edge sequences into non-overlapping ranges.

## Dependencies
The file depends on layout abstractions `Byte`, `Reference`, `Region`, `Tree`, `Type`, and `Uninhabited`, plus crate `Map`/`Set` aliases and `smallvec` for compact edge sets.

## Integration Points
`maybe_transmutable` consumes `bytes_from`, `refs_from`, and `get_uninit_edge_dst` while comparing source and destination layouts. The module is re-exported from `layout/mod.rs` for internal use.

## Risks
The byte-range union mutates peeked ranges and assumes sorted, non-overlapping runs. Bugs here directly change validity-language inclusion checks. The global atomic state counter is fine for identity but can make debug output order-sensitive.

## Test/Build Signals
Unit tests in `maybe_transmutable/tests.rs` exercise DFA union, bool layouts, and transmutability over DFA representations. Benchmarks cover `Dfa::from_tree` and transmute checks.
