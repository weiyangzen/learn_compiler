# Research: sources/rust/library/std/src/io/stdio/tests.rs

## Purpose

`stdio/tests.rs` validates synchronization and unwind-safety behavior for standard I/O handles and locks. It focuses on lock robustness across panics and correct mutual exclusion between independently created handles and locks.

## Important APIs/Data Structures

- Tests `Stdout`, `StdoutLock`, `Stderr`, `StderrLock`, `Stdin`, and `StdinLock`.
- Uses `UnwindSafe` and `RefUnwindSafe` marker traits.
- Uses threads, `sync_channel`, `Arc<Mutex<Vec<State>>>`, and local helper traits `Stdio` and `StdioOwnedLock`.
- The local `State` enum records lock-acquisition/release ordering.

## Control Flow

The unwind-safety tests instantiate generic assertions requiring `UnwindSafe + RefUnwindSafe` for output/error handles and locks.

`panic_doesnt_poison` spawns a thread that creates and locks stdin, stdout, and stderr, then panics. After joining the panic, the main test reacquires all three locks, proving the panic did not leave the global locks unusable.

`test_lock_stderr`, `test_lock_stdin`, and `test_lock_stdout` call a generic `test_lock` helper. The helper starts two threads: one acquires a handle lock and holds it while the second tries to acquire another lock for the same global stream. Synchronous channels orchestrate the order, and a shared log records the expected sequence.

## Dependencies

The file depends on `stdio.rs` public and private-in-module items through `use super::*`. It depends on the standard-library thread and channel implementation, and it is ignored on targets without threads such as emscripten and wasi for the threading tests.

## Integration Points

These tests directly exercise the global locking model in `stdin`, `stdout`, and `stderr`. They validate that handles returned by repeated constructor calls share the same underlying lock and that owned `'static` locks block ordinary handle locks as intended.

The panic test integrates with the recovery behavior in `Stdin::lock` and with non-poisoning/reentrant behavior for stdout and stderr.

## Risks

The tests prove lock ordering for a controlled two-thread scenario, but they do not cover output capture, recursive printing, stdout cleanup, terminal detection, EBADF fallback, or byte-level stdio behavior.

Because the helper uses channels as phase gates, incorrect channel sequencing could deadlock the test. The current expected log is the main behavioral oracle.

## Test/Build Signals

Successful test execution signals that stdio locks remain usable after panic and that global stream handles provide mutual exclusion across threads. `cfg_attr` ignores thread-dependent tests on no-thread targets, which is an expected build/test signal rather than a failure.
