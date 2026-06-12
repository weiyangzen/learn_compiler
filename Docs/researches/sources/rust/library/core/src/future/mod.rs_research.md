# Research: sources/rust/library/core/src/future/mod.rs

## Purpose

`future/mod.rs` is the public module root for core asynchronous primitives. It wires submodules together, re-exports stable and unstable future APIs, and defines compiler-only resume context plumbing for lowered async code.

## Important APIs and Data Structures

- Re-exports: `Future`, `IntoFuture`, `Pending`, `pending`, `PollFn`, `poll_fn`, `Ready`, `ready`, unstable `AsyncDrop`, `async_drop_in_place`, and `join`.
- `ResumeTy(NonNull<Context<'static>>)` is a hidden lang item used by lowered generators/futures.
- `get_context` is `#[lang = "get_context"]` and converts `ResumeTy` back to `&mut Context`.

## Control Flow

Normal users interact through the re-exported helpers and traits. Compiler-lowered async code carries a `ResumeTy` raw context pointer, then `get_context` reconstructs the current `Context` during polling. `ResumeTy` is manually marked `Send` and `Sync` so raw pointer storage does not make all futures non-send.

## Dependencies

The file depends on `crate::ptr::NonNull`, `crate::task::Context`, and the sibling future submodules. It uses lang items and unstable `gen_future` internals.

## Integration Points

This module is the `core::future` namespace consumed by user code, rustdoc, compiler lowering of `.await`, and feature-gated async internals such as async drop and `join!`.

## Risks

`get_context` is unsafe because callers must provide a valid context pointer with suitable lifetime and mutability. Changing re-export stability or module names can break public API paths or compiler lang item resolution. `ResumeTy` send/sync impls depend on the compiler controlling the raw pointer lifecycle.

## Test and Build Signals

Signals include core API stability checks, async lowering compiletests, rustdoc for `core::future`, send/sync behavior for generated futures, and feature-gated tests for unstable re-exports.
