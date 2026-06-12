# Research: sources/rust/src/tools/clippy/tests/ui/declare_interior_mutable_const.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::declare_interior_mutable_const`, `clippy::missing_const_for_thread_local`. It contains 200 line(s) and 28 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`, `make_ptr`, `casted_to_cell_ptr`
- structs: `CellStruct`, `NestedCell`, `Assoc`, `AssocCell`
- enums: `CellEnum`, `GenericEnumCell`, `GenericNestedEnumCell`
- traits: `ConstDefault`, `CellTrait`, `CellWithAssoc`, `WithAssoc`, `WithLayeredAssoc`, `WithGenericAssoc`, `WithGenericAssocCell`
- type aliases: `T`
- constants/statics: `_`, `UNSAFE_CELL`, `REF_CELL`, `CELL`, `fn`, `PTR`, `VALUE`, `TRANSMUTED_PTR`, `... (23 more)`
- impl targets: `Assoc`, `AssocCell`, `u32`, `Cell<T>`, `Option<Cell<T>>`, `GenericEnumCell<T>`, `GenericNestedEnumCell<T>`, `CellWithAssoc`, `... (2 more)`
- lint attribute surface: `deny(clippy::declare_interior_mutable_const)`, `allow(clippy::missing_const_for_thread_local)`

## Control Flow
- `for` iteration
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- import `core::cell::{Cell, RefCell, UnsafeCell}`
- import `core::mem::{ManuallyDrop, MaybeUninit}`
- import `core::ptr`
- import `core::sync::atomic::AtomicUsize`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::declare_interior_mutable_const`, `clippy::missing_const_for_thread_local`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.
- Raw pointers/unsafe expressions are intentional probes; simplifying them can remove the lint trigger or crash reproducer.

## Test/Build Signals
- crate attribute `#![deny(clippy::declare_interior_mutable_const)]`
- crate attribute `#![allow(clippy::missing_const_for_thread_local)]`
- 28 inline diagnostic expectation anchor(s)

