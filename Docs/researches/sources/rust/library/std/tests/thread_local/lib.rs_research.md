# Research: sources/rust/library/std/tests/thread_local/lib.rs

## Purpose
This is the crate root for the thread-local tests. It enables the `cfg_target_thread_local` feature and selects which TLS test modules participate for the current target.

## Important APIs/Data Structures
- `#![feature(cfg_target_thread_local)]` enables cfg checks used by the nested tests.
- `mod tests` contains destructor, state, and cross-thread TLS behavior tests.
- `mod dynamic_tests` contains runtime-initialized TLS tests.

## Control Flow
The root conditionally includes `tests` except on `emscripten` and `wasi`, where the standard thread model is unavailable or unsuitable. `dynamic_tests` is always included.

## Dependencies
This file depends only on Rust module inclusion and target cfg evaluation. Its child modules provide the actual API usage.

## Integration Points
It is the integration point that turns the TLS test directory into a test crate. Target filtering here prevents unsuitable tests from building or running on no-thread targets.

## Risks
Changing cfg gates could either hide important tests on supported targets or try to compile destructor/thread tests where the platform cannot support them.

## Test/Build Signals
Successful build confirms the module graph and feature gate are accepted. Runtime signals come from the included child modules.
