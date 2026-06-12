# Research: sources/rust/src/bootstrap/Cargo.toml

## Purpose
This manifest defines the Rust bootstrap crate, its binaries, features, dependencies, dev dependencies, and compile-time profile choices.

## Important APIs/Data Structures
The package is `bootstrap 0.0.0`, edition `2024`, with `build.rs` and default binary `bootstrap`. It defines library path `src/lib.rs` and binaries `bootstrap`, `rustc`, and `rustdoc`. Features include `build-metrics` and `tracing`. Dependencies are intentionally pinned for several build-sensitive crates, including `cc = "=1.2.28"` and `cmake = "=0.1.54"`.

## Control Flow
Cargo uses the manifest to build the bootstrap binary and shim binaries. Feature flags add metrics or tracing dependencies. Target-specific dependency sections add `junction` and `windows` on Windows.

## Dependencies
Dependencies cover CLI parsing (`clap`), serialization (`serde`, `toml`, `serde_json`), archives (`tar`, `xz2`), hashing (`sha2`), filesystem walking, object parsing, process opening, and optional telemetry/tracing. Windows dependencies enable job/process/time/security APIs used by bootstrap internals.

## Integration Points
`bootstrap.py` invokes Cargo against this manifest. `build.rs` injects `BUILD_TRIPLE`. The `rustc` and `rustdoc` binaries are used as Cargo shims during staged compiler builds.

## Risks
Dependency bumps can require bootstrap code changes and can fail some targets, as noted in the manifest comments. Optional feature dependencies must remain aligned with feature definitions. Profile choices trade dependency debuginfo against bootstrap diagnostics.

## Test/Build Signals
Signals include building the default `bootstrap` binary, building shim binaries, running bootstrap unit tests, and Windows target builds. `--features tracing` and `--features build-metrics` should compile when enabled.
