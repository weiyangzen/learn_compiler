# Research: sources/rust/library/std_detect/tests/macro_trailing_commas.rs

## Purpose
This file verifies that all architecture feature-detection macros accept both normal invocation syntax and a trailing comma form, for example `is_x86_feature_detected!("sse",)`.

## Important APIs/Data Structures
- Architecture macros under test: ARM, AArch64/Arm64EC, LoongArch, PowerPC, RISC-V, s390x, and x86/x86_64 detection macros.
- Crate-level `cfg_attr` feature gates enable `stdarch_internal` plus target-specific detection features only for matching architectures.
- `#[macro_use] extern crate std_detect` imports the macros when the target architecture supports them.

## Control Flow
Each architecture-specific test is compiled only for its target. The test body evaluates one or more feature macro invocations with and without a trailing comma, discarding the result. The goal is successful parsing, expansion, and compilation rather than checking runtime values.

## Dependencies
The file depends on `std_detect` macro exports and Rust unstable feature gates for the target being compiled. It has no direct dependency on target-specific detector internals.

## Integration Points
This test protects the macro interface consumed by user code and by other stdarch tests. It complements `cpu-detection.rs`, which focuses on broader feature-name coverage but does not systematically verify trailing comma syntax.

## Risks
A macro grammar refactor can accidentally reject trailing commas for one architecture while preserving normal invocation syntax. Since tests are `cfg`-gated, a breakage only appears on CI targets that compile the affected architecture.

## Test/Build Signals
Success is compile-time and runtime trivial. The test passes if the macro invocations compile and execute. CI matrix breadth is important because each architecture block is skipped on unrelated targets.
