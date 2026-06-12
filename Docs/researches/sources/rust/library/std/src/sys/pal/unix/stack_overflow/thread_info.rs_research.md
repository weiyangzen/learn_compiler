# Research: sources/rust/library/std/src/sys/pal/unix/stack_overflow/thread_info.rs

## Purpose
This file stores per-thread stack overflow metadata in a way that can be queried from an asynchronous signal handler without using normal thread-local storage.

## Important APIs and Data Structures
`ThreadInfo` stores the OS thread id, optional thread name, and guard page range. Static state includes an outer `Mutex`, an inner `AtomicUsize` spin lock, and a `BTreeMap<usize, ThreadInfo>` keyed by the address of thread-local `errno`. Public functions are `with_current_info`, `set_current_info`, and `delete_current_info`.

## Control Flow
`set_current_info` collects thread id/name, locks the outer mutex, acquires the spin lock using the current `errno` address as owner identity, and inserts metadata. `delete_current_info` removes that entry. `with_current_info` is signal-handler-facing: it tries to acquire the spin lock, detects recursive ownership as a fatal signal during metadata mutation, gives up after many spins, and invokes the supplied callback with the current entry if found.

## Dependencies
The file depends on `BTreeMap`, `Mutex`, atomics, `errno_location`, `Range`, `spin_loop`, and thread naming/id helpers.

## Integration Points
`stack_overflow.rs` uses this module to print accurate thread names and ids when a SIGSEGV/SIGBUS occurs in a stack guard page.

## Risks
The static mutable map is safe only under the custom locking discipline. Signal-handler access can freeze other threads and is intended only immediately before abort. Using `errno` address as a thread key depends on POSIX thread-specific errno behavior.

## Test and Build Signals
There are no direct tests. Validation is by stack overflow handling on targets that enable this module.
