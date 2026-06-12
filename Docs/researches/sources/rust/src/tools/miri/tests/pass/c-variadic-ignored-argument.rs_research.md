# Research: sources/rust/src/tools/miri/tests/pass/c-variadic-ignored-argument.rs

## Purpose
This file is a self-contained Miri pass test focused on C variadic function ABI handling. Within the listed subset it contributes coverage for Miri pass-test coverage for Rust runtime and language semantics, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: Some platforms ignore ZSTs, meaning that the argument is not passed, even though it is part of the callee's ABI. Test that this doesn't trip any asserts. NOTE: this  test only succeeds when the `()` argument uses `Passmode::Ignore`. For some targets,

## Important APIs/Data Structures
- Public or local functions exercised: `variadic`.
- Local data structures: structs none; enums none; traits none.
- Imported APIs: no explicit `use` items.
- Semantics touched by the code include `unsafe`, `assert`, `extern "C"`.

## Control Flow
`main` drives the test by invoking or constructing `variadic`. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
The helper functions isolate the interesting operation from `main`, which makes failures easier to attribute to a specific semantic case.

## Dependencies
The source declares other directives `//@ ignore-target: windows # does not ignore ZST arguments`; `//@ ignore-target: powerpc # does not ignore ZST arguments`; `//@ ignore-target: s390x # does not ignore ZST arguments`; `//@ ignore-target: sparc # does not ignore ZST arguments`; `#![feature(c_variadic)]`.
Runtime dependencies are Rust ABI lowering and C ABI call handling. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.

## Risks
- the test intentionally uses unsafe or raw-pointer operations, so small interpreter-model changes can flip pass/fail behavior.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
