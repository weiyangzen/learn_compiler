# Research: sources/rust/library/std/src/sys/alloc/wasm.rs

## Purpose
Provides a pure Rust `dlmalloc`-based `System` allocator for wasm targets without Emscripten or WASI runtimes.

## Important APIs/Data Structures
Defines `SyncDlmalloc`, global `DLMALLOC: SyncUnsafeCell<_>`, `GlobalAlloc for System`, and an internal `lock` module. With wasm atomics, the lock is an `AtomicI32` spin lock; without atomics, `lock()` is a no-op.

## Control Flow
Every allocation method acquires `lock::lock()` then calls the matching dlmalloc operation. On atomics-enabled wasm, contended threads spin instead of using `i32.atomic.wait`; on non-atomic wasm, the target is treated as single-threaded.

## Dependencies
Depends on `dlmalloc`, `SyncUnsafeCell`, wasm target features, and atomics.

## Integration Points
Selected for `target_family = "wasm"` after more specific runtime-backed allocation targets. It supplies allocation for wasm environments where memory growth instructions are the underlying resource.

## Risks
The atomics path can waste CPU under contention, especially on browser main threads that cannot block. The global allocator depends on dlmalloc and wasm memory growth semantics.

## Test/Build Signals
Build signals are `target_feature = "atomics"` cfgs and wasm target selection. Tests should cover threaded and non-threaded wasm allocation configurations.
