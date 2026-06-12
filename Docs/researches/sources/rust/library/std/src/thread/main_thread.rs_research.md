# Research: sources/rust/library/std/src/thread/main_thread.rs

## Purpose
This file stores the Rust `ThreadId` of the main thread so std can report the name `"main"` even when the main thread handle is created lazily or has been destroyed.

## Important APIs/Data Structures
On targets with 64-bit atomics, `MAIN: AtomicU64` stores the id. On other targets, `INIT: AtomicBool` and `static mut MAIN: MaybeUninit<ThreadId>` store it with acquire/release initialization.

## Control Flow
`get()` returns `ThreadId::from_u64(MAIN.load(...))` on atomic targets, or checks `INIT` before reading `MAIN` on fallback targets. Unsafe `set(id)` stores the id and may only be called once by runtime startup.

## Dependencies
It depends on `ThreadId`, atomics, and `MaybeUninit` for the fallback path.

## Integration Points
`thread::Thread::name()` and `cname()` compare a handle's id against `main_thread::get()`. `current::with_current_name()` uses it when no current thread handle is available.

## Risks
`set()` is unsafe because multiple writes would violate the intended singleton identity. Pre-main calls can still observe missing or incorrect main-thread naming, as documented.

## Test/Build Signals
Indirect coverage comes from thread name tests and runtime startup tests. Cross-target builds validate atomic and fallback storage paths.
