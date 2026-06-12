# Research: sources/rust/src/tools/miri/tests/pass/function_calls/abi_compat.rs

## Purpose
This file is a self-contained Miri pass test focused on Rust function-call mechanics and argument/return handling. Within the listed subset it contributes coverage for function call ABI, symbol export, tail-call, and target-feature behavior, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: This checks ABI compatibility both for arguments and return values, in both directions. And then we do the same for `extern "C"`.

## Important APIs/Data Structures
- Public or local functions exercised: `id`, `test_abi_compat`, `id`, `id_c`, `test_abi_newtype`.
- Local data structures: structs `Zst`, `Wrapper`, `Wrapper2`, `Wrapper2a`, `Wrapper3`; enums `Either`, `Either2`, `Wrapper4`; traits none.
- Imported APIs: `use std::rc::Rc`, `use std::{mem, num, ptr}`.
- Semantics touched by the code include `unsafe`, `Box`, `extern "C"`, `transmute`, `repr`, `MaybeUninit`, `NonNull`, `ptr::`.

## Control Flow
`main` drives the test by invoking or constructing `test_abi_compat`, `new`, `unwrap`, `dangling`, `fn`, `optimizations`, `Wrapper`, `Left`, `Right`, `repr`, plus 1 more. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
The helper functions isolate the interesting operation from `main`, which makes failures easier to attribute to a specific semantic case.

## Dependencies
The source declares other directives `#![feature(never_type)]`; `#[derive(Copy, Clone, Default)]`; `#[repr(transparent)]`; `#[derive(Copy, Clone)]`; `#[derive(Copy, Clone)]`; `#[derive(Copy, Clone)]`.
Runtime dependencies are standard allocation, collection, or allocator interfaces; Rust ABI lowering and C ABI call handling; raw pointer, metadata, and provenance operations. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.
Because it lives under `function_calls`, it is part of the call ABI and invocation-behavior coverage used to catch regressions in interpreter call handling.

## Risks
- the test intentionally uses unsafe or raw-pointer operations, so small interpreter-model changes can flip pass/fail behavior.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
