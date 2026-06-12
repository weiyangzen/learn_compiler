# Research: sources/rust/tests/ui/rfcs/rfc-1857-stabilize-drop-order/drop-order.rs

## Purpose
- This Rust UI test focuses on drop order guarantees. It is expected to compile and run successfully, using a compact crate to pin compiler behavior for `drop-order.rs`.
- Source comments describe intent: This struct is used to record the order in which elements are dropped / Structs / Tuple structs.

## Important APIs/Data Structures
- Declared items include 3 structs, 7 fns, 1 enum: `struct PushOnDrop`, `fn new`, `fn drop`, `struct TestStruct`, `struct TestTupleStruct`, `enum TestEnum`, `fn test_drop_tuple`, `fn test_drop_struct`, `fn test_drop_enum`, `fn test_drop_list`, `fn main`.
- Notable crate/item attributes: `#![allow(dead_code, unreachable_code)]`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover destructor ordering; runtime assertions/macros: `assert_eq!`, `panic!`.

## Dependencies
- Rust paths pulled into scope: `std::cell::RefCell`, `std::rc::Rc`, `std::panic::{self, AssertUnwindSafe, UnwindSafe}`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `run-pass`; `needs-unwind`.

## Risks
- Runtime assertions or drop-order checks can become flaky only if evaluation order, optimization, or panic location behavior changes.

## Test/Build Signals
- Compiletest directives: `run-pass`; `needs-unwind`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `assert_eq!`, `panic!`.

## Source-Local Evidence
- Line count: 224; non-empty lines: 198.
- Item count by scan: 11; inline diagnostic count: 0; directive count: 2.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
