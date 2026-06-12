# Research: sources/rust/src/tools/miri/tests/pass/box-custom-alloc-aliasing.rs

## Purpose
This file is a self-contained Miri pass test focused on Box with a custom allocator and allocator aliasing. Within the listed subset it contributes coverage for Miri pass-test coverage for Rust runtime and language semantics, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: Regression test for <https://github.com/rust-lang/miri/issues/3341>: If `Box` has a local allocator, then it can't be `noalias` as the allocator may want to access allocator state based on the data pointer.

## Important APIs/Data Structures
- Public or local functions exercised: `pop`, `push`, `new`, `find_bin`, `allocate`, `deallocate`, `v1`, `v2`.
- Local data structures: structs `MyBin`, `MyAllocator`; enums none; traits none.
- Static/constant state: statics none; consts `BIN_SIZE`.
- Imported APIs: `use std::alloc::{AllocError, Allocator, Layout}`, `use std::cell::{Cell, UnsafeCell}`, `use std::mem`, `use std::ptr::{self, NonNull, addr_of}`, `use std::thread::{self, ThreadId}`.
- Semantics touched by the code include `unsafe`, `assert`, `assert_eq!`, `thread::`, `Box`, `Vec`, `Cell`, `UnsafeCell`, `repr`, `NonNull`, `ptr::`, `alloc`, `dealloc`.

## Control Flow
`main` drives the test by invoking or constructing `new`, `v1`, `v2`, `wrapping_add`. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
The helper functions split the scenario into 8 focused checks, keeping each assertion close to the language feature or library API being interpreted.

## Dependencies
The source declares revisions `//@revisions: stack tree tree_implicit_writes`; compile flags `//@[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`; `//@[tree]compile-flags: -Zmiri-tree-borrows`; other directives `#![feature(allocator_api)]`; `#[repr(align(128))]`.
Runtime dependencies are standard threading APIs and Miri deterministic/preemption scheduling; standard allocation, collection, or allocator interfaces; Rust ABI lowering and C ABI call handling; raw pointer, metadata, and provenance operations; interior mutability primitives. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.

## Risks
- the test intentionally uses unsafe or raw-pointer operations, so small interpreter-model changes can flip pass/fail behavior.
- the result can depend on deterministic scheduling assumptions and precise happens-before modeling.
- compile flags are part of the contract; removing them can make the test cover a different semantics.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
