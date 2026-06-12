# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/cli/prime_caches.rs

## Purpose
This file implements the `prime-caches` CLI command, which benchmarks startup-style project loading and explicit cache priming.

## Important APIs/Data Structures
`flags::PrimeCaches::run` constructs a normal rust-analyzer `Config`, loads a `ProjectWorkspace`, then calls `ide_db::prime_caches::parallel_prime_caches`. It uses `StopWatch` for timing and memory measurements.

## Control Flow
The command normalizes the requested path, builds config-derived Cargo and proc-macro settings, discovers a single manifest, loads the workspace without prefill, prints load time/memory, primes caches using the requested thread count or physical core count, and prints cache-priming time/memory.

## Dependencies
It depends on `load_cargo`, `project_model`, `profile`, `vfs`, `num_cpus`, and rust-analyzer config APIs.

## Integration Points
This command mirrors rust-analyzer startup cache priming in a batch benchmark context. It intentionally separates workspace loading from cache priming so performance measurements are clearer.

## Risks
Results depend on local machine core count, filesystem state, proc-macro behavior, and Cargo metadata/build-script configuration. It does not simulate a long editing session, as stated in the file header.

## Test/Build Signals
The command prints load and priming timings plus allocated memory to stderr. There are no local unit tests.
