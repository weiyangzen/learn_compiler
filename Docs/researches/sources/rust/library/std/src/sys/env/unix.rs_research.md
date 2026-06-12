# Research: sources/rust/library/std/src/sys/env/unix.rs

## Purpose
Implements Unix environment enumeration, lookup, and mutation with locking around libc environment access.

## Important APIs/Data Structures
Defines platform-specific `environ()` accessors, static `ENV_LOCK: RwLock<()>`, `env_read_lock`, `env`, `getenv`, unsafe `setenv`, and unsafe `unsetenv`.

## Control Flow
`env` read-locks, obtains the environment pointer (`_NSGetEnviron`, FreeBSD `dlsym`, or POSIX `environ`), walks null-terminated entries, parses `key=value`, and returns owned pairs. `getenv` read-locks around `libc::getenv`. Mutation converts inputs to C strings, write-locks, and calls `libc::setenv` or `unsetenv`.

## Dependencies
Depends on `libc`, Unix `OsStringExt`, `CStr`, `memchr`, `RwLock`, `PoisonError`, `cvt`, and `run_with_cstr`.

## Integration Points
Selected by `env/mod.rs` for Unix-family targets. Apple and FreeBSD have custom environ retrieval paths.

## Risks
The lock only protects Rust-mediated access; foreign C code can mutate concurrently. C strings reject interior NULs. Platform environ symbols differ and are cfg-sensitive.

## Test/Build Signals
Build coverage across Unix targets is key. Tests should cover parsing malformed entries, keys starting with `=`, mutation, and platform environ lookup.
