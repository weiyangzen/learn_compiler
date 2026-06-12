# Research: sources/rust/library/std/src/sys/thread_local/destructors/list.rs

## Purpose
`thread_local/destructors/list.rs` implements a generic thread-local destructor list for targets that need Rust to track destructors directly. It stores destructor entries in thread-local state and runs them at thread shutdown.

## Important APIs/Data Structures
- `static DTORS: RefCell<Vec<(*mut u8, unsafe extern "C" fn(*mut u8)), System>>`.
- `unsafe register(t, dtor)` appends a pointer/destructor pair and enables the thread-local guard.
- `unsafe run()` drains and invokes registered destructors.

## Control Flow
Each registration pushes a destructor entry into the per-thread vector and calls `guard::enable()` so shutdown will run the list. `run()` repeatedly pops entries and calls their destructor functions, allowing destructors to register more destructors during cleanup.

## Dependencies
- `crate::alloc::System`, `RefCell`, and `Vec`.
- `crate::sys::thread_local::guard`.

## Integration Points
- Used by TLS implementations without a native destructor registration mechanism.
- `guard::enable()` arranges for `run()` to be called at the right thread-exit point.

## Risks
- Destructors can register more destructors, so run order and repeated draining must stay correct.
- Raw pointers and extern destructors are unsafe and depend on TLS object lifetime.
- `RefCell` assumes access is thread-local, not shared across threads.

## Test/Build Signals
- TLS tests should cover multiple destructors, destructor registration during destruction, and order-sensitive cleanup.
- Leak checks can validate that all registered entries are drained.
