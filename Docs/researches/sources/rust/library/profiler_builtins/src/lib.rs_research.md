# Research: sources/rust/library/profiler_builtins/src/lib.rs

## Purpose
This is the Rust library stub for the profiler runtime crate. It marks the crate as the profiler runtime while leaving actual runtime implementation to linked compiler-rt objects.

## Important APIs/Data Structures
The file declares no public Rust functions or types. Its important attributes are `#![no_core]`, `#![profiler_runtime]`, staged API metadata for `profiler_runtime_lib`, and internal feature gates including `no_core` and `profiler_runtime`.

## Control Flow
There is no runtime Rust control flow. The compiler recognizes crate-level attributes, while `build.rs` supplies native profiler symbols.

## Dependencies
The crate intentionally avoids `core` and `std`. Its functional dependency is the compiler's interpretation of `#[profiler_runtime]` plus the native library produced or linked by the build script.

## Integration Points
Rustc and bootstrap treat this crate as an internal runtime component. Instrumented code links against symbols supplied through this crate's build output.

## Risks
Any accidental item or dependency could break the no-core runtime role. The crate depends on unstable internal compiler attributes, so it is tightly coupled to rustc internals and not portable as an ordinary library.

## Test/Build Signals
Library-level tests, docs, and benches are disabled by the manifest. Validation is successful compilation with internal features and successful final linkage of profiling-enabled binaries.
