# Research: sources/rust/src/tools/miri/tests/pass/coerce_non_capture_closure_to_fn_ptr.rs

## Purpose
This file is a self-contained Miri pass test focused on closure capture, layout, call, and drop behavior. Within the listed subset it contributes coverage for Miri pass-test coverage for Rust runtime and language semantics, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: use to first make the closure FnOnce() before making it fn()

## Important APIs/Data Structures
- Public or local functions exercised: `force_once0`, `force_once1`, `force_mut0`, `force_mut1`.
- Local data structures: structs none; enums none; traits none.
- Static/constant state: statics `FOO`, `BAR`; consts none.
- Imported APIs: no explicit `use` items.
- Semantics touched by the code include `unsafe`, `assert`, `assert_eq!`.

## Control Flow
`main` drives the test by invoking or constructing `FOO`, `BAR`, `fn`, `bar`, `Fn`, `boo`, `f`, `force_once0`, `force_mut0`, `g`, plus 2 more. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
The helper functions isolate the interesting operation from `main`, which makes failures easier to attribute to a specific semantic case.

## Dependencies
No explicit test directives are present; the file relies on the default Miri pass-test configuration.
Runtime dependencies are raw pointer, metadata, and provenance operations. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.

## Risks
- the test intentionally uses unsafe or raw-pointer operations, so small interpreter-model changes can flip pass/fail behavior.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
