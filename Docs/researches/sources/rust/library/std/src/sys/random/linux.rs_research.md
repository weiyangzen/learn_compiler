# Research: sources/rust/library/std/src/sys/random/linux.rs

## Purpose
Implements Linux and Android random-byte generation with secure and HashMap-specific behavior. It prefers `getrandom` and falls back to random devices when necessary.

## Important APIs and Data Structures
Exports `fill_bytes` and `hashmap_random_keys`. Internal state includes atomics for `GETRANDOM_AVAILABLE`, `GRND_INSECURE_AVAILABLE`, `URANDOM_READY`, and a cached `/dev/urandom` `OnceLock<File>`.

## Control Flow
`getrandom(bytes, insecure)` first tries a weak libc/raw syscall path. Secure calls use flags `0`; insecure HashMap keys try `GRND_INSECURE`, then `GRND_NONBLOCK`, then `/dev/urandom`. If secure fallback is needed, it polls `/dev/random` until the CPRNG is initialized before reading `/dev/urandom`. `fill_bytes` calls the secure path; `hashmap_random_keys` fills 16 bytes through the insecure path and splits them into two `u64`s.

## Dependencies
Uses Linux libc constants, weak syscall helpers, `/dev/random`, `/dev/urandom`, `poll`, `OnceLock`, and atomics.

## Integration Points
Selected by `random/mod.rs` for Linux and Android. Provides a target-specific `hashmap_random_keys` override to avoid early-boot blocking where possible.

## Risks
Entropy readiness and seccomp behavior are subtle. Cached availability flags affect future calls. The fallback must avoid deadlocking HashMap initialization while preserving secure behavior for general random bytes.

## Test and Build Signals
No local tests in the file; validation comes from Linux/Android std tests and cfg builds. Comments document kernel-version assumptions and future cleanup points.
