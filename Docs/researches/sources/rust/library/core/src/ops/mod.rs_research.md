# Research: sources/rust/library/core/src/ops/mod.rs

## Purpose

`mod.rs` is the public facade for `core::ops`. It documents Rust's overloadable operators, declares the operator submodules, and reexports the traits and range types that make up the module API.

## Important APIs/Data Structures

- Submodules: `arith`, `async_function`, `bit`, `control_flow`, `coroutine`, `deref`, `drop`, `function`, `index`, `index_range`, `range`, `try_trait`, and `unsize`.
- Stable operator traits: arithmetic, bitwise, deref, drop, function, index, and range types.
- Unstable exports: async function traits, coroutine traits, `DerefPure`, `Receiver`, `LegacyReceiver`, `IntoBounds`, one-sided range traits, `Try`, `FromResidual`, `Residual`, `Yeet`, `CoerceUnsized`, and `DispatchFromDyn`.
- Crate-private exports: `IndexRange`, `ChangeOutputType`, and `NeverShortCircuit`.

## Control Flow

There is no runtime control flow beyond module loading and reexports. The file establishes the namespace by declaring private implementation modules and selectively exposing their public items with stability attributes. Documentation explains which operators can be overloaded and the intended semantics for operator trait implementations.

## Dependencies

The file depends on all sibling `ops` modules and Rust stability attributes. The public API shape also depends on the compiler recognizing many exported items as lang items in their defining modules.

## Integration Points

Every user-facing `core::ops` import comes through this facade. The prelude, standard library, compiler diagnostics, rustdoc, and generic library code rely on these reexports being stable and correctly gated. Crate-private reexports support internal iterator and indexing implementations without exposing helper types publicly.

## Risks

Incorrect stability attributes or reexport visibility can accidentally stabilize an API, hide a stable API, or break feature-gated code. Removing or renaming a reexport affects source compatibility even if the implementation module remains unchanged. The facade must also avoid exposing internal helpers like `IndexRange` publicly.

## Test/Build Signals

Signals include rustdoc output for `core::ops`, stability-check tests, prelude/import compile tests, feature-gate tests for unstable exports, and downstream-style tests importing each public trait from `core::ops` or `std::ops`. Build failures in any sibling module will surface through this module.
