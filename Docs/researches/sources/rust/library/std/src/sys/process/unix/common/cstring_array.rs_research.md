# Research: sources/rust/library/std/src/sys/process/unix/common/cstring_array.rs

## Purpose
Implements owned, null-terminated C string pointer arrays for argv and environment blocks. It bridges safe Rust `CString` ownership with C APIs that expect `*const *const c_char`.

## Important APIs and Data Structures
`CStringArray` stores a `Vec<*const c_char>` where the final element is always null. `CStringIter` iterates all non-null entries. Public methods include `with_capacity`, `write`, `push`, `as_ptr`, and `iter`; indexing returns `&CStr`.

## Control Flow
Creation allocates room for strings plus a terminator and immediately pushes the terminator. `push` first appends a new null terminator, then replaces the previous terminator with the raw `CString` pointer, preserving termination if allocation panics. `write` replaces an existing entry and reconstructs the old raw pointer for drop. `Drop` reconstructs and drops every owned string except the terminator.

## Dependencies
Uses `CString`, `CStr`, raw C char pointers, `mem::replace`, and `ptr::null`. It has manual `Send` and `Sync` impls because it models a vector of owned C strings despite storing raw pointers.

## Integration Points
Used by Unix process command setup for argv and envp. Platform spawn and exec implementations pass `as_ptr()` directly to `execvp`, `posix_spawnp`, `fdio_spawn_etc`, or VxWorks spawn calls.

## Risks
Ownership invariants are manual: every non-null pointer must originate from `CString::into_raw` exactly once. Mutating the vector outside these methods would be unsound, so the raw pointer storage remains private.

## Test and Build Signals
No dedicated test file in this work item, but behavior is exercised by command spawning and env construction tests. The `push` ordering specifically guards panic safety.
