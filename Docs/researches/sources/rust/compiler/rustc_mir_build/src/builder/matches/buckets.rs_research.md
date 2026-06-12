# Research: sources/rust/compiler/rustc_mir_build/src/builder/matches/buckets.rs

## Purpose

`buckets.rs` partitions match candidates by the outcome of a selected test. It decides which candidates can be routed to exactly one branch, mutates fully matched candidates by removing the tested match pair, and leaves candidates unpartitioned when the test is irrelevant or ambiguous.

## Important APIs and Data Structures

- `PartitionedCandidates` contains `target_candidates`, an `FxIndexMap<TestBranch, Vec<&mut Candidate>>`, and `remaining_candidates`.
- `Builder::partition_candidates_into_buckets` performs the ordered partitioning loop.
- `choose_bucket_for_candidate` determines whether one candidate fits a branch of a test and whether its match pair is fully matched.
- Key match data types are `Candidate`, `Test`, `TestKind`, `TestBranch`, `TestableCase`, `PatConstKind`, and `SliceLenOp`.

## Control Flow

Partitioning scans candidates in order. For each candidate, it finds a match pair at the tested place and asks `choose_bucket_for_candidate` which branch, if any, it belongs to. Once a candidate cannot be bucketed, partitioning stops and all remaining candidates stay in `remaining_candidates`, preserving ordered match semantics.

`choose_bucket_for_candidate` handles variant switches, integer switches, boolean tests, slice-length tests, range tests, string/scalar equality tests, deref tests, and never tests. If a branch fully entails a match pair, that pair is removed and replaced with its subpairs, then match pairs are resorted so or-patterns move to the end.

## Dependencies

This file depends on match candidate structures from the matches module, MIR `Place`, `FxIndexMap`, ordering comparisons, span bug reporting, and the builder's type context for constant/range queries.

## Integration Points

The match lowering algorithm uses this after selecting a test for a match place. The returned branch buckets drive construction of test-specific control-flow, while unbucketed candidates remain for later testing. Candidate mutation connects directly to `MatchPairTree` decomposition from `match_pair.rs`.

## Risks

The invariant is that a bucketed candidate must match in exactly one branch of the test. Range and switch-int interactions are especially subtle because adding a switch value can conflict with a previously bucketed range in the failure branch. Stopping at the first unbucketed candidate preserves the illusion of ordered tests; changing that can reorder pattern semantics.

## Test/Build Signals

Signals include match tests for overlapping arms, or-patterns, variants, booleans, integer constants and ranges, float/scalar equality, strings, slice exact/minimum lengths, deref patterns, never patterns, and guard/order interactions. MIR dumps should show candidates narrowed by removing entailed pairs and keeping ambiguous candidates for later branches.
