# Research: sources/rust/library/core/src/intrinsics/mir.rs

## Purpose

`intrinsics/mir.rs` provides unstable internal tooling for writing custom MIR inside Rust source, primarily for rustc tests.

## Important APIs and Data Structures

- `BasicBlock` distinguishes normal and cleanup blocks.
- `UnwindTerminateReason` represents unwind termination causes and is re-exported as `ReasonAbi` and `ReasonInCleanup`.
- The `define!` macro creates diagnostic-item helper functions that panic if executed normally.
- MIR helper functions include terminators (`Return`, `Goto`, `Unreachable`, `Drop`, `Call`, `TailCall`, `UnwindResume`), unwind actions, storage statements, `Assume`, `Checked`, `Move`, `Static`, `Discriminant`, `SetDiscriminant`, `Offset`, `Field`, `Variant`, and cast helpers.
- Macros `mir!`, `place!`, `__internal_extract_let!`, `__internal_remove_let!`, and `__internal_declare_basic_blocks!` transform custom MIR syntax into compiler-recognized scaffolding.

## Control Flow

Users annotate a function with `#[custom_mir]` and place a `mir!` block inside. The macro declares basic block values, declares locals including `RET`, extracts inline `let` declarations, emits debuginfo markers, removes `let` syntax into assignments, and leaves a structure that rustc's custom MIR builder recognizes. Helper functions serve as syntax markers rather than real runtime functions.

## Dependencies

The file depends on compiler features `custom_mir` and `core_intrinsics`, rustc diagnostic items, MIR dialect/phase handling in the compiler, and core traits such as `ptr::Pointee` and `marker::DiscriminantKind` in helper signatures.

## Integration Points

This module is consumed by rustc UI/MIR tests that need to construct MIR forms not expressible in ordinary Rust. Compiler code in MIR building recognizes these diagnostic items and macro-expanded patterns.

## Risks

The API is intentionally unstable and can ICE on malformed input. Helper functions panic if they ever run as normal Rust, so correct compiler recognition is mandatory. Macro parsing is limited and supports only documented MIR constructs. Type inference can fail for projections such as `Field`, requiring explicit annotations.

## Test and Build Signals

Signals include rustc custom MIR compiletests, UI tests for expected borrow-check and MIR validation failures, MIR dump comparisons, and successful documentation examples under the required feature gates.
