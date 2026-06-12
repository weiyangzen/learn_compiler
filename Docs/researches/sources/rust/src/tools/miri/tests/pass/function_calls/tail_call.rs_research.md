# Research: sources/rust/src/tools/miri/tests/pass/function_calls/tail_call.rs

## Purpose
This file is a self-contained Miri pass test focused on Rust function-call mechanics and argument/return handling. Within the listed subset it contributes coverage for function call ABI, symbol export, tail-call, and target-feature behavior, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: this is of course very silly, but we need to demonstrate mutual recursion somehow so...

## Important APIs/Data Structures
- Public or local functions exercised: `factorial`, `factorial_acc`, `mutually_recursive_identity`, `switch`, `advance`, `advance_with_extra_steps`, `non_scalar`, `f`.
- Local data structures: structs none; enums none; traits none.
- Imported APIs: no explicit `use` items.
- Semantics touched by the code include `assert`, `assert_eq!`.

## Control Flow
`main` drives the test by invoking or constructing `factorial`, `mutually_recursive_identity`, `non_scalar`, `factorial_acc`, `switch`, `advance_with_extra_steps`, `advance`, `f`. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
The helper functions split the scenario into 8 focused checks, keeping each assertion close to the language feature or library API being interpreted.

## Dependencies
The source declares other directives `#![allow(incomplete_features)]`; `#![feature(explicit_tail_calls)]`.
Runtime dependencies are only the Rust standard library and the Miri compiletest harness. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.
Because it lives under `function_calls`, it is part of the call ABI and invocation-behavior coverage used to catch regressions in interpreter call handling.

## Risks
- the main risk is silent loss of coverage if assertions are weakened or the file stops exercising its edge case.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
