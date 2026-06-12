# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-api/src/lib.rs

## Purpose

Defines the public client-side facade for rust-analyzer's external proc-macro server process. It exposes protocol version constants, protocol format selection, macro kinds, dylib handles, loaded macro handles, and server error reporting.

## Important APIs and Data Structures

Key APIs are `ProcMacroClient::spawn`, `ProcMacroClient::with_io_channels`, `ProcMacroClient::load_dylib`, `ProcMacroClient::exited`, `MacroDylib::new`, and `ProcMacro::expand`. Core data structures are `ProtocolFormat`, `ProcMacroKind`, `ProcMacroClient`, `MacroDylib`, `ProcMacro`, and `ServerError`; the `version` module declares the current API version and feature milestones.

## Control Flow

A client constructs a worker pool by spawning or injecting server processes, loads a dylib through the pool, receives one `ProcMacro` per exported macro, and later calls `ProcMacro::expand`. Expansion may rewrite the fixup AST id for older rust-analyzer-span server versions before picking a worker and delegating the request.

## Dependencies

Depends on `paths`, `semver`, `span`, `tt`, the local `pool`, `process`, `legacy_protocol`, `bidirectional_protocol`, and serde for `ProcMacroKind`. Feature gates pull in proc-macro internals or rustc-private crates when built with sysroot ABI or in-tree support.

## Integration Points

This is the API consumed by rust-analyzer proper and test harnesses. It integrates process management (`process.rs`), load balancing (`pool.rs`), legacy and bidirectional protocols, and server version negotiation into a single client abstraction.

## Risks

Compatibility risk centers on protocol version constants and fixup span rewriting. A too-new server is rejected during process startup, while older versions need AST id swapping. Pool size must be nonzero because `ProcMacroServerPool::new` indexes the first worker.

## Test and Build Signals

The file is indirectly covered by client/server integration tests that spawn in-memory IO channels, load `proc-macro-test`, and expand macros. Build signals include feature combinations `sysroot-abi` and `in-rust-tree`, plus compile checks that the version constants and protocol format display strings stay usable by the CLI.
