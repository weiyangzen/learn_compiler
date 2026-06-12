# Research: sources/rust/src/tools/miri/tests/pass/both_borrows/smallvec.rs

## Purpose
This file is a self-contained Miri pass test focused on small-vector storage and aliasing behavior. Within the listed subset it contributes coverage for borrow-model behavior under both Stacked Borrows and Tree Borrows revisions, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: This test represents a core part of `SmallVec`'s `extend_impl`. What makes it interesting as a test is that it relies on Stacked Borrow's "quirk" in a fundamental, hard-to-fix-without-full-trees way.

## Important APIs/Data Structures
- Public or local functions exercised: `new`, `new_inline`, `as_mut_ptr_inline`, `new`, `on_heap`, `value`, `new`, `is_zst`, `as_mut_ptr`, `len`.
- Local data structures: structs `TaggedLen`, `SmallVec`; enums none; traits none.
- Static/constant state: statics none; consts `fn`, `fn`, `fn`, `unsafe`, `fn`, `fn`, `fn`, `fn`, `fn`, `fn`, plus 1 more.
- Imported APIs: `use std::marker::PhantomData`, `use std::mem::{ManuallyDrop, MaybeUninit}`, `use std::ptr::NonNull`.
- Semantics touched by the code include `unsafe`, `assert`, `Vec`, `repr`, `Drop`, `ManuallyDrop`, `MaybeUninit`, `NonNull`, `ptr::`.

## Control Flow
`main` drives the test by invoking or constructing `new`, `as_mut_ptr`, `len`, `write`. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
The helper functions split the scenario into 10 focused checks, keeping each assertion close to the language feature or library API being interpreted.

## Dependencies
The source declares revisions `//@revisions: stack tree tree_implicit_writes`; compile flags `//@[tree]compile-flags: -Zmiri-tree-borrows`; `//@[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`; other directives `#![feature(rustc_attrs)]`; `#[repr(C)]`; `#[rustc_no_writable]`; `#[repr(transparent)]`; `#[derive(Clone, Copy)]`; `#[repr(C)]`.
Runtime dependencies are standard allocation, collection, or allocator interfaces; raw pointer, metadata, and provenance operations. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.
Because it lives under `both_borrows`, the same scenario is intended to exercise multiple borrow-tracking implementations and catch differences between Stacked Borrows and Tree Borrows.

## Risks
- the test intentionally uses unsafe or raw-pointer operations, so small interpreter-model changes can flip pass/fail behavior.
- compile flags are part of the contract; removing them can make the test cover a different semantics.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
