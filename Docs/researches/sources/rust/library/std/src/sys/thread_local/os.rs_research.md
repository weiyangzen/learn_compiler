# Research: sources/rust/library/std/src/sys/thread_local/os.rs

## Purpose
This file implements the `thread_local!` backend for platforms where TLS is provided through OS/library keys rather than native `#[thread_local]` statics. Values are heap allocated per thread and stored under a platform TLS key.

## Important APIs/Data Structures
`thread_local_inner!` emits a static `Storage<T, ALIGN>`. `Storage` owns a `LazyKey`. `Value<T>` stores the user value and the key it is stored under. `AlignedSystemBox<T, ALIGN>` is a custom `System`-allocated box that supports over-alignment. `LocalPointer` wraps a no-destructor `LazyKey` for raw pointer TLS.

## Control Flow
`Storage::get()` forces the key and reads the current pointer. A pointer address greater than one is an initialized value; null means uninitialized; address one means destruction is running and returns null. `try_initialize()` allocates a value, stores it in TLS, drops any recursively initialized old value, and returns the value reference. `destroy_value()` sets the TLS slot to the destruction sentinel, drops and deallocates the value, clears the slot, and re-enables the guard for later cleanup.

## Dependencies
It depends on the selected key backend, `guard`, `abort_on_dtor_unwind`, `System` allocator, `Layout`, `Cell`, `PhantomData`, `ManuallyDrop`, `catch_unwind`, and pointer utilities.

## Integration Points
`sys/thread_local/mod.rs` selects this for key-based TLS targets. `thread/local.rs` receives thunks from `thread_local_inner!`. `thread/current.rs` stores current-thread handles through `LocalPointer`.

## Risks
This backend has substantial unsafe pointer and allocator logic. It must avoid the global allocator because global allocators may use TLS. Sentinel pointer values must never be valid `Value<T>` pointers. Reentrant initialization and destructor-time access are explicitly handled but fragile.

## Test/Build Signals
Key backend tests, `thread_local!` tests, `LocalKey` helper tests, and thread cleanup tests exercise this code. Over-alignment behavior is tied to `rustc_align_static` macro tests and target builds.
