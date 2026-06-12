# Research: sources/rust/src/tools/miri/tests/pass/disjoint-array-accesses.rs

## Purpose
This file is a self-contained Miri pass test focused on disjoint array access aliasing. Within the listed subset it contributes coverage for Miri pass-test coverage for Rust runtime and language semantics, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: This is a regression test for issue #135671 where a MIR refactor about arrays and their lengths unexpectedly caused borrowck errors for disjoint borrows of array elements, for which we had no tests. This is a collection of a few code samples from that issue.

## Important APIs/Data Structures
- Public or local functions exercised: `one`, `two`, `three`.
- Local data structures: structs `Test`; enums none; traits none.
- Imported APIs: no explicit `use` items.

## Control Flow
`main` drives the test by invoking or constructing `one`, `two`, `three`. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
The helper functions isolate the interesting operation from `main`, which makes failures easier to attribute to a specific semantic case.

## Dependencies
The source declares revisions `//@revisions: stack tree tree_implicit_writes`; compile flags `//@[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`; `//@[tree]compile-flags: -Zmiri-tree-borrows`.
Runtime dependencies are only the Rust standard library and the Miri compiletest harness. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.

## Risks
- compile flags are part of the contract; removing them can make the test cover a different semantics.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
