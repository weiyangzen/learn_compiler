# Research: sources/rust/src/tools/miri/src/shims/unix/env.rs

## Purpose
This file implements Unix environment-variable storage and process-environment shims, plus selected process identity and system information helpers.

## Important APIs/Data Structures
`UnixEnvVars` stores a map from environment names to target-memory `name=value` C strings and an `environ` extern-static place. It provides construction, `environ`, pointer lookup, and value lookup. The extension trait implements `getenv`, `setenv`, `unsetenv`, `getcwd`, `chdir`, `update_environ`, `getpid`, `unix_gettid`, `uname`, and macOS `pthread_threadid_np`.

## Control Flow
Initialization allocates each `name=value` string and an `environ` pointer array with trailing null. `getenv` returns a pointer to the value portion by offsetting past `name=`. `setenv` and `unsetenv` validate names, update the map, deallocate replaced strings, and rebuild the environ block. `getcwd` and `chdir` interact with the host unless isolation rejects them. `uname` fills target `utsname` fields with Miri and target-architecture values.

## Dependencies
The module depends on host `std::env`, OS-string/path helpers, last-error helpers, Miri allocation/deallocation, target OS metadata, rustc layout APIs, and thread ID conversion helpers.

## Integration Points
Unix foreign dispatchers route libc environment and process calls here. Time shims read `TZ` through environment storage. Extern static handling exposes `environ`.

## Risks
Environment mutation reallocates `environ`, so stale pointers behave like normal deallocated Miri memory. Host current directory operations are nondeterministic and rejected in isolation. `uname` returns Miri-specific values, not host kernel values. Name validation uses lossy string checks for `=`.

## Test/Build Signals
Tests should cover initialization, `getenv` value offsets, `setenv` replacement and invalid names, `unsetenv`, `environ` rebuilding, isolation behavior for `getcwd` and `chdir`, path conversion, `uname` field sizes, `getpid`, `gettid`, and macOS thread ID lookup.
