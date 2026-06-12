# Research: sources/rust/compiler/rustc_thread_pool/Cargo.toml

## Purpose
Defines the crate metadata, dependencies, and explicit test targets for `rustc_thread_pool`, the rustc fork of Rayon's core thread-pool APIs.

## Important APIs/Data Structures
The package is named `rustc_thread_pool`, version `0.0.0`, edition 2021, licensed MIT or Apache-2.0. Runtime dependencies are `crossbeam-deque`, `crossbeam-utils`, and `smallvec`. Dev dependencies include `rand`, `rand_xorshift`, `scoped-tls`, and Unix-only `libc`.

## Control Flow
Cargo reads this manifest to compile the library and manually listed integration tests. The comment notes that declaring one `[[test]]` requires declaring all integration tests manually.

## Dependencies
`crossbeam-deque` powers work-stealing queues. `smallvec` supports small temporary job buffers. Test dependencies support randomized tests, scoped TLS, and Unix-specific behavior.

## Integration Points
The manifest integrates the crate with Rust's workspace build, unit tests in source modules, and named integration tests such as `stack_overflow_crash`, `double_init_fail`, `init_zero_threads`, `scope_join`, `simple_panic`, and `scoped_threadpool`.

## Risks
Dependency version changes can affect scheduling, memory ordering, or test behavior. Adding integration tests without updating this manifest can leave them unrun. Since this crate is a fork for rustc, external Rayon assumptions must be checked before dependency or API updates.

## Test/Build Signals
`cargo test -p rustc_thread_pool` or equivalent workspace test commands should compile the manifest, unit tests, doc compile-fail tests, and all listed integration tests.
