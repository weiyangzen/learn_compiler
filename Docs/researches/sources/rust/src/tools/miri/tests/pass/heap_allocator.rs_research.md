# Research: sources/rust/src/tools/miri/tests/pass/heap_allocator.rs

## Purpose
This file is a self-contained Miri pass test focused on heap allocation and deallocation behavior. Within the listed subset it contributes coverage for Miri pass-test coverage for Rust runtime and language semantics, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: old size < new size old size == new size old size > new size

## Important APIs/Data Structures
- Public or local functions exercised: `check_alloc`, `check_align_requests`, `global_to_box`, `box_to_global`.
- Local data structures: structs none; enums none; traits none.
- Imported APIs: `use std::alloc::{Allocator, Global, Layout, System}`, `use std::ptr::NonNull`, `use std::slice`.
- Semantics touched by the code include `unsafe`, `assert`, `assert_eq!`, `Box`, `Vec`, `NonNull`, `ptr::`, `alloc`, `dealloc`.

## Control Flow
`main` drives the test by invoking or constructing `check_alloc`, `check_align_requests`, `global_to_box`, `box_to_global`. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
The helper functions isolate the interesting operation from `main`, which makes failures easier to attribute to a specific semantic case.

## Dependencies
The source declares other directives `#![feature(allocator_api, slice_ptr_get)]`; `#[rustfmt::skip] // https://github.com/rust-lang/rustfmt/issues/3255`.
Runtime dependencies are standard allocation, collection, or allocator interfaces; raw pointer, metadata, and provenance operations. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.

## Risks
- the test intentionally uses unsafe or raw-pointer operations, so small interpreter-model changes can flip pass/fail behavior.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
