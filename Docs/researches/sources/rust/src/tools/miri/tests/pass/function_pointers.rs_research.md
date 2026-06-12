# Research: sources/rust/src/tools/miri/tests/pass/function_pointers.rs

## Purpose
This file is a self-contained Miri pass test focused on function pointer values, calls, and casts. Within the listed subset it contributes coverage for Miri pass-test coverage for Rust runtime and language semantics, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: A generic function, to make its address unstable Check that `i` always has the same address. This is not guaranteed but Miri currently uses a fixed address for non-inlineable monomorphic functions.

## Important APIs/Data Structures
- Public or local functions exercised: `answer`, `answer`, `f`, `g`, `h`, `i`, `return_fn_ptr`, `call_fn_ptr`, `indirect`, `indirect_mut`, plus 7 more.
- Local data structures: structs none; enums none; traits `Answer`.
- Imported APIs: `use std::mem`, `use utils::check_nondet`.
- Semantics touched by the code include `unsafe`, `assert`, `assert_eq!`, `Box`, `transmute`.

## Control Flow
`main` drives the test by invoking or constructing `call_fn_ptr`, `indirect`, `indirect_mut`, `indirect_once`, `indirect2`, `indirect_mut2`, `indirect_once2`, `indirect3`, `indirect_mut3`, `indirect_once3`, plus 6 more. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
The helper functions split the scenario into 17 focused checks, keeping each assertion close to the language feature or library API being interpreted.

## Dependencies
The source declares other directives `#![allow(unpredictable_function_pointer_comparisons)]`; `#[path = "../utils/mod.rs"]`; `#[inline(never)]`; `#[inline(never)] // optimizations mask the non-determinism we test for below`.
Runtime dependencies are standard allocation, collection, or allocator interfaces; raw pointer, metadata, and provenance operations. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.

## Risks
- the test intentionally uses unsafe or raw-pointer operations, so small interpreter-model changes can flip pass/fail behavior.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
