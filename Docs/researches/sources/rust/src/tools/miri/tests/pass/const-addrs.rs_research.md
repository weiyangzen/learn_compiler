# Research: sources/rust/src/tools/miri/tests/pass/const-addrs.rs

## Purpose
This file is a self-contained Miri pass test focused on constant evaluation and promoted/static address handling. Within the listed subset it contributes coverage for Miri pass-test coverage for Rust runtime and language semantics, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: The interpreter used to create a new AllocId every time it evaluates any const. This caused unbounded memory use in Miri. This test verifies that we only create a bounded amount of addresses for any given const.

## Important APIs/Data Structures
- Public or local functions exercised: `const_addr`.
- Local data structures: structs none; enums none; traits none.
- Static/constant state: statics none; consts `EVALS`.
- Imported APIs: `use std::collections::HashSet`.
- Semantics touched by the code include `assert`, `assert_eq!`, `alloc`.

## Control Flow
`main` drives the test by invoking or constructing `new`, `insert`, `const_addr`, `len`, `as_bytes`, `as_ptr`, `addr`. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
The helper functions isolate the interesting operation from `main`, which makes failures easier to attribute to a specific semantic case.

## Dependencies
The source declares compile flags `//@compile-flags: -Zinline-mir=no`.
Runtime dependencies are standard allocation, collection, or allocator interfaces. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.

## Risks
- compile flags are part of the contract; removing them can make the test cover a different semantics.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
