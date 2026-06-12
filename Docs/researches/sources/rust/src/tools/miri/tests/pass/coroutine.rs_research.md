# Research: sources/rust/src/tools/miri/tests/pass/coroutine.rs

## Purpose
This file is a self-contained Miri pass test focused on coroutine/generator state-machine execution. Within the listed subset it contributes coverage for Miri pass-test coverage for Rust runtime and language semantics, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: We are not moving the `t` around until it gets dropped, so this is okay. Test if the coroutine is valid (according to type invariants). For self-referential coroutines however this is UB!

## Important APIs/Data Structures
- Public or local functions exercised: `basic`, `finish`, `never`, `smoke_resume_arg`, `drain`, `drop`, `expect_drops`, `uninit_fields`, `conjure`, `run`.
- Local data structures: structs `DropMe`; enums `Never`; traits none.
- Static/constant state: statics `DROPS`; consts none.
- Imported APIs: `use std::fmt::Debug`, `use std::mem::ManuallyDrop`, `use std::ops::Coroutine`, `use std::ops::CoroutineState::{self, *}`, `use std::pin::Pin`, `use std::ptr`, `use std::sync::atomic::{AtomicUsize, Ordering}`.
- Semantics touched by the code include `unsafe`, `assert`, `assert_eq!`, `panic`, `Atomic`, `Ordering`, `Box`, `Vec`, `Pin`, `Drop`, `ManuallyDrop`, `ptr::`.

## Control Flow
`main` drives the test by invoking or constructing `basic`, `smoke_resume_arg`, `uninit_fields`. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
The helper functions split the scenario into 10 focused checks, keeping each assertion close to the language feature or library API being interpreted.

## Dependencies
The source declares revisions `//@revisions: stack tree tree_implicit_writes`; compile flags `//@[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`; `//@[tree]compile-flags: -Zmiri-tree-borrows`; other directives `#![feature(coroutines, coroutine_trait, never_type, stmt_expr_attributes)]`; `#[coroutine]`; `#[coroutine]`; `#[coroutine]`; `#[coroutine]`; `#[coroutine]`.
Runtime dependencies are `std::sync::atomic` memory-ordering primitives; standard allocation, collection, or allocator interfaces; raw pointer, metadata, and provenance operations; pinning, futures, coroutine, or generator lowering. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.

## Risks
- the test intentionally uses unsafe or raw-pointer operations, so small interpreter-model changes can flip pass/fail behavior.
- atomic ordering changes in Miri or libstd may affect whether the scenario is considered synchronized.
- compile flags are part of the contract; removing them can make the test cover a different semantics.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
