# Research: sources/rust/library/core/src/task/mod.rs

## Purpose

`task/mod.rs` is the top-level `core::task` module for asynchronous task primitives. It assembles the poll type, wake/context machinery, and the `ready!` macro into the public `core::task` API.

The file owns module wiring and stability annotations. The actual implementations live in `poll.rs`, `wake.rs`, and `ready.rs`.

## Important APIs/Data Structures

- `pub use self::poll::Poll;` exposes the stable `Poll<T>` enum used by `Future::poll`.
- `pub use self::wake::{Context, ContextBuilder, LocalWaker, RawWaker, RawWakerVTable, Waker};` exposes task wake and context types from the sibling `wake` module.
- `pub use ready::ready;` exposes the stable `ready!` macro.
- Private module declarations are `mod poll;`, `mod wake;`, and `mod ready;`.

## Control Flow

There is no runtime logic in this file. Compile-time control flow is module inclusion plus public reexport. Stability attributes mark the futures API as stable since Rust 1.36 and the `ready!` macro as stable since Rust 1.64.

The module documentation anchors the concept that these types and traits are for asynchronous tasks, while each submodule defines the behavior of its own item.

## Dependencies

- `sources/rust/library/core/src/task/poll.rs` defines `Poll<T>`.
- `sources/rust/library/core/src/task/wake.rs` defines context and waker types, although that file is outside this work item.
- `sources/rust/library/core/src/task/ready.rs` defines the `ready!` macro.
- `core::future::Future` depends on these exported task types for the poll contract.

## Integration Points

- User code imports `core::task::Poll`, `Context`, and `Waker` through this module.
- `std::task` reexports or mirrors these core task primitives for standard-library users.
- Async executors use `Context` and `Waker`; futures and streams use `Poll` and often `ready!`.
- Rustdoc groups the asynchronous task surface under this module path.

## Risks

- Reexport changes are breaking API changes because downstream code imports these exact names.
- Stability annotations must remain aligned with the submodule items.
- `wake.rs` is a dependency but not in this research subset, so this report only records its exported names and integration role.

## Test/Build Signals

- Building `core` validates all three task submodules and public reexports.
- Rustdoc should show `Poll`, waker/context types, and `ready!` under `core::task`.
- Compile tests for futures should import these items through `core::task` and verify the stable paths remain available.
