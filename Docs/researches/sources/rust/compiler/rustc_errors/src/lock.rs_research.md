# Research: sources/rust/compiler/rustc_errors/src/lock.rs

## Purpose
This file provides a platform abstraction for acquiring a named global lock used to prevent diagnostic output interleaving across compiler processes on Windows. On non-Windows platforms it is a no-op guard.

## Important APIs and data structures
The public crate-local API is `acquire_global_lock(name: &str) -> Box<dyn Any>`. On Windows, nested `Handle` and `Guard` structs manage a Win32 mutex handle and release it on drop. On non-Windows, the function returns `Box::new(())`.

## Control flow
The Windows path converts the name to a C string, creates or opens a named mutex with `CreateMutexA`, waits indefinitely with `WaitForSingleObject`, accepts both normal and abandoned acquisition results, and returns a guard whose drop calls `ReleaseMutex`; the handle wrapper closes the handle on drop. Any unexpected Win32 result panics. The non-Windows path does no synchronization.

## Dependencies
The Windows implementation depends on the `windows` crate's Foundation and Threading APIs. Both paths return `Box<dyn Any>` so callers can hold an opaque guard without exposing platform-specific types.

## Integration points
`annotate_snippet_emitter_writer::emit_to_destination` acquires this lock before writing a rendered diagnostic. The module comment notes the lock exists for Windows synchronization needs, especially around hosts where global serialization is required.

## Risks
Windows drop implementations unwrap Win32 cleanup calls and can panic if release or close fails. `CString::new` rejects names with interior NUL bytes. A global named mutex can create cross-process contention or deadlock if an external process misuses the same name, though abandoned mutexes are accepted.

## Test/build signals
There are no local tests. Build signal is platform-specific: Windows builds validate Win32 imports, while non-Windows builds compile only the no-op path. Runtime signal comes indirectly from diagnostics not interleaving under Windows UI or integration tests.
