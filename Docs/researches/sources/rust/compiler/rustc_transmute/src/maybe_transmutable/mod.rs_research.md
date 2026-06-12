# Research: sources/rust/compiler/rustc_transmute/src/maybe_transmutable/mod.rs

## Purpose
This file implements the core algorithm for deciding whether one layout is transmutable into another, producing unconditional, rejected, or conditional answers.

## Important APIs/Data Structures
`MaybeTransmutableQuery<L, C>` carries source layout, destination layout, assumptions, and a `QueryContext`. Implementations exist for rustc `Ty`, layout `Tree`, and layout `Dfa`. `Quantifier` selects universal or existential reasoning based on validity assumptions.

## Control Flow
The rustc path converts `Ty` values to `Tree`s and maps layout errors to `Reason`s. The tree path prunes definitions, rejects inhabited source to uninhabited destination, removes destination safety-invariant paths unless safety is assumed, and converts to DFAs. The DFA path memoizes `(src_state, dst_state)` answers, accepts truncation, permits extension only through destination uninit edges, compares byte transitions with universal or existential quantification, and compares reference transitions with mutability, alignment, size, lifetime, immutability, and recursive transmutability conditions.

## Dependencies
It depends on layout `Tree`, `Dfa`, `Reference`, byte-edge `union`, `QueryContext`, crate `Answer`, `Condition`, `Reason`, and `ensure_sufficient_stack` for recursion.

## Integration Points
`TransmuteTypeEnv::is_transmutable` calls this module in rustc builds. Unit tests call it over both tree and DFA representations. Conditions returned here can become later proof obligations for nested references and lifetimes.

## Risks
The validity assumption changes quantification from for-all to exists, which is semantically sensitive. Reference handling has multiple safety dimensions: shared-to-mut is rejected, stricter destination alignment can be rejected, larger referents are rejected, and mutable destinations require bidirectional referent transmutability. Cache correctness is essential for recursive DFA graphs.

## Test/Build Signals
`maybe_transmutable/tests.rs` covers safety, size, bool validity, uninit, alternatives, DFA union, char, nonzero, references, and benchmarks. Failures are strong signals of algorithmic regression.
