# Research: sources/rust/src/tools/miri/tests/pass/dyn-arbitrary-self.rs

## Purpose
This file is a self-contained Miri pass test focused on dynamic trait object dispatch and metadata. Within the listed subset it contributes coverage for Miri pass-test coverage for Rust runtime and language semantics, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: This method isn't object-safe yet. Unsized by-value `self` is object-safe (but not callable without unsized_locals), but wrappers around `Self` currently are not. FIXME (mikeyhew) uncomment this when unsized rvalues object-safety is implemented

## Important APIs/Data Structures
- Public or local functions exercised: `pin_box_dyn`, `bar`, `bar`, `stdlib_pointers`, `by_rc`, `by_arc`, `by_pin_mut`, `by_pin_box`, `by_rc`, `by_arc`, plus 15 more.
- Local data structures: structs `Ptr`, `Wrapper`; enums none; traits `Foo`, `Trait`, `Trait`, `Foo`.
- Imported APIs: `use std::pin::Pin`, `use std::pin::Pin`, `use std::rc::Rc`, `use std::sync::Arc`, `use std::marker::Unsize`, `use std::ops::{CoerceUnsized, Deref, DispatchFromDyn}`, `use std::ptr`.
- Semantics touched by the code include `assert`, `assert_eq!`, `Box`, `Pin`, `ptr::`.

## Control Flow
`main` drives the test by invoking or constructing `pin_box_dyn`, `stdlib_pointers`, `pointers_and_wrappers`, `raw_ptr_receiver`. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
The helper functions split the scenario into 25 focused checks, keeping each assertion close to the language feature or library API being interpreted.

## Dependencies
The source declares revisions `//@revisions: stack tree tree_implicit_writes`; compile flags `//@[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`; `//@[tree]compile-flags: -Zmiri-tree-borrows`; other directives `#![feature(arbitrary_self_types_pointers, unsize, coerce_unsized, dispatch_from_dyn)]`; `#![feature(rustc_attrs)]`.
Runtime dependencies are standard allocation, collection, or allocator interfaces; raw pointer, metadata, and provenance operations; pinning, futures, coroutine, or generator lowering. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.

## Risks
- the test intentionally uses unsafe or raw-pointer operations, so small interpreter-model changes can flip pass/fail behavior.
- compile flags are part of the contract; removing them can make the test cover a different semantics.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
