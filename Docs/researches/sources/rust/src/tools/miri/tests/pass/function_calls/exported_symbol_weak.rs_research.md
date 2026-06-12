# Research: sources/rust/src/tools/miri/tests/pass/function_calls/exported_symbol_weak.rs

## Purpose
This file is a self-contained Miri pass test focused on Rust function-call mechanics and argument/return handling. Within the listed subset it contributes coverage for function call ABI, symbol export, tail-call, and target-feature behavior, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: FIXME move this module to a separate crate once aux-build is allowed This currently depends on the fact that miri skips the codegen check that denies multiple symbols with the same name.

## Important APIs/Data Structures
- Public or local functions exercised: `foo`, `bar`, `bar`, `foo`, `bar`.
- Local data structures: structs none; enums none; traits none.
- Imported APIs: no explicit `use` items.
- Semantics touched by the code include `unsafe`, `assert`, `assert_eq!`, `extern "C"`.

## Control Flow
`main` drives the test by invoking or constructing `foo`, `bar`. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
The helper functions isolate the interesting operation from `main`, which makes failures easier to attribute to a specific semantic case.

## Dependencies
The source declares other directives `#![feature(linkage)]`; `#[no_mangle]`; `#[linkage = "weak"]`; `#[no_mangle]`; `#[linkage = "weak"]`; `#[no_mangle]`.
Runtime dependencies are Rust ABI lowering and C ABI call handling. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.
Because it lives under `function_calls`, it is part of the call ABI and invocation-behavior coverage used to catch regressions in interpreter call handling.

## Risks
- the test intentionally uses unsafe or raw-pointer operations, so small interpreter-model changes can flip pass/fail behavior.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
