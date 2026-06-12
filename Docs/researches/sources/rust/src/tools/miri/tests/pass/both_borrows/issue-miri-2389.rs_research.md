# Research: sources/rust/src/tools/miri/tests/pass/both_borrows/issue-miri-2389.rs

## Purpose
This file is a self-contained Miri pass test focused on issue miri 2389. Within the listed subset it contributes coverage for borrow-model behavior under both Stacked Borrows and Tree Borrows revisions, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: empty the stack to unknown (via SRW reborrow from wildcard) Do a non-SRW reborrow from wildcard to start building up a stack again. Now new refs start being inserted at idx 0, pushing the unique_range up.

## Important APIs/Data Structures
- Public or local functions exercised: no helper functions beyond `main`.
- Local data structures: structs none; enums none; traits none.
- Imported APIs: `use std::cell::Cell`.
- Semantics touched by the code include `unsafe`, `Cell`.

## Control Flow
`main` drives the test by invoking or constructing `new`, `unknown`, `read`. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
All behavior is expressed inline, so any failure maps directly to the file-level scenario.

## Dependencies
The source declares revisions `//@revisions: stack tree tree_implicit_writes`; compile flags `//@[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`; `//@compile-flags: -Zmiri-permissive-provenance`; `//@[tree]compile-flags: -Zmiri-tree-borrows`.
Runtime dependencies are interior mutability primitives. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.
Because it lives under `both_borrows`, the same scenario is intended to exercise multiple borrow-tracking implementations and catch differences between Stacked Borrows and Tree Borrows.

## Risks
- the test intentionally uses unsafe or raw-pointer operations, so small interpreter-model changes can flip pass/fail behavior.
- compile flags are part of the contract; removing them can make the test cover a different semantics.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
