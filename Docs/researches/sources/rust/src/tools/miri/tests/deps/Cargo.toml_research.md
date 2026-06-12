# Research: sources/rust/src/tools/miri/tests/deps/Cargo.toml

## Purpose
This manifest is part of the dependency fixture set. It defines package `miri-test-deps`, version `0.1.0`, edition `2021` and shapes how Cargo builds or tests the fixture at `sources/rust/src/tools/miri/tests/deps` under Miri.

## Important APIs/Data Structures
Important data is TOML package/workspace metadata and dependency tables. Notable entries: dependencies: libc = "0.2"; dependencies: num_cpus = "1.10.1"; dependencies: cfg-if = "1"; dependencies: getrandom_01 = { package = "getrandom", version = "0.1" }; dependencies: getrandom_02 = { package = "getrandom", version = "0.2", features = ["js"] }; dependencies: getrandom_03 = { package = "getrandom", version = "0.3" }; target.'cfg(not(any(target_arch = "wasm32", target_arch = "wasm64")))'.dependencies: tempfile = "3"; target.'cfg(not(any(target_arch = "wasm32", target_arch = "wasm64")))'.dependencies: page_size = "0.6"; target.'cfg(not(any(target_arch = "wasm32", target_arch = "wasm64")))'.dependencies: tokio = { version = "1", features = ["macros", "rt-multi-thread", "time", "net", "fs", "sync", "signal", "io-util"] }; target.'cfg(not(any(target_arch = "wasm32", target_arch = "wasm64")))'.dependencies: futures = { version = "0.3.0", default-features = false, features = ["alloc", "async-await"] }; target.'cfg(windows)'.dependencies: windows-sys = { version = "0.61", features = [

## Control Flow
Cargo consumes this file before any Rust code in the fixture runs. Workspace membership, target declarations, crate types, build dependencies, and dev dependencies determine which host artifacts and target artifacts cargo-miri must build.

## Dependencies
Dependencies are the crates and path members named in the manifest; the file also depends on Cargo manifest semantics rather than Rust runtime APIs.

## Integration Points
Integrated by Miri compiletest dependency handling. It is a build graph input, so cargo-miri behavior is tested through package selection, target discovery, dependency resolution, and host/target separation.

## Risks
Manifest drift can accidentally remove the behavior being tested, change package selection, or make output references unstable. Path dependencies are especially sensitive because they decide whether code is treated as local crate code or external dependency code.

## Test/Build Signals
Build signal is successful `cargo miri` resolution for this package. Test signal is the surrounding cargo-miri runner observing expected stdout/stderr and target directory layout.
