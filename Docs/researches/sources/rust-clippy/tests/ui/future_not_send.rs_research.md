# Research: sources/rust-clippy/tests/ui/future_not_send.rs

## Purpose
This UI test exercises `clippy::future_not_send`, `clippy::manual_async_fn` coverage for future not send scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::future_not_send, clippy::manual_async_fn
- Functions: private_future, public_future, public_send, private_future2, public_future2, public_send2, generic_future, maybe_send_generic_future, maybe_send_generic_future2, generic_future_always_unsend, generic_future_send, unclear_future
- Structs: Dummy
- Impl blocks: Dummy
- API families used: synchronization/futures

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Async functions create futures whose captures and yield points are analyzed at compile time.

## Dependencies
- Crate attributes: #![warn(clippy::future_not_send)]
- Imports: std::cell::Cell; std::future::Future; std::rc::Rc; std::sync::Arc

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::future_not_send, clippy::manual_async_fn, allowing the harness to run the focused scenario without external setup.

## Risks
- Async desugaring can move captured values across yield points, making Send-ness and lifetime diagnostics sensitive.

## Test/Build Signals
- Source size: 110 lines, 2035 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::future_not_send)].
- No source-side expectation comments were detected; expected output is implied by the active lint attributes and code patterns.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
