# Research: sources/rust/src/tools/miri/tests/pass/box-custom-alloc.rs

## Purpose
This file is a self-contained Miri pass test focused on Box operations with custom allocator APIs. Within the listed subset it contributes coverage for Miri pass-test coverage for Rust runtime and language semantics, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: / `Box<T, G>` is a `ScalarPair` where the 2nd component is the allocator. Make the allocator itself so big that the Box is not even a ScalarPair any more. / `Box<T, G>` is an `Aggregate`.

## Important APIs/Data Structures
- Public or local functions exercised: `allocate`, `deallocate`, `hello`, `hello`, `test1`, `allocate`, `deallocate`, `test2`.
- Local data structures: structs `OnceAlloc`, `OnceAllocRef`; enums none; traits `MyTrait`, `TheTrait`.
- Imported APIs: `use std::alloc::{AllocError, Allocator, Layout}`, `use std::cell::Cell`, `use std::mem::MaybeUninit`, `use std::ptr::{self, NonNull}`.
- Semantics touched by the code include `unsafe`, `assert`, `assert_eq!`, `Box`, `Cell`, `MaybeUninit`, `NonNull`, `ptr::`, `alloc`, `dealloc`.

## Control Flow
`main` drives the test by invoking or constructing `test1`, `test2`. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
The helper functions split the scenario into 8 focused checks, keeping each assertion close to the language feature or library API being interpreted.

## Dependencies
The source declares revisions `//@revisions: stack tree tree_implicit_writes`; compile flags `//@[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`; `//@[tree]compile-flags: -Zmiri-tree-borrows`; other directives `#![feature(allocator_api)]`.
Runtime dependencies are standard allocation, collection, or allocator interfaces; raw pointer, metadata, and provenance operations; interior mutability primitives. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.

## Risks
- the test intentionally uses unsafe or raw-pointer operations, so small interpreter-model changes can flip pass/fail behavior.
- compile flags are part of the contract; removing them can make the test cover a different semantics.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
