# Research: sources/rust/library/std/tests/run-time-detect.rs

## Purpose
This file checks that std exposes runtime CPU feature detection macros for supported architectures and that each accepted feature string compiles.

## Important APIs/Data Structures
The tests use `std::arch::is_arm_feature_detected!`, `is_aarch64_feature_detected!`, `is_powerpc_feature_detected!`, `is_powerpc64_feature_detected!`, `is_s390x_feature_detected!`, and `is_x86_feature_detected!`. Feature-gated crate attributes enable unstable detection sets on relevant targets.

## Control Flow
Each architecture-specific test is cfg-gated. The body prints the boolean result of many feature macro invocations. There are no expected true/false values because the host CPU determines results; compiling and executing the macro calls is the objective.

## Dependencies
The file depends on `std::arch` macros and target cfg attributes. Some architectures require nightly feature gates such as `stdarch_arm_feature_detection`, `stdarch_aarch64_feature_detection`, `stdarch_powerpc_feature_detection`, and `s390x_target_feature`.

## Integration Points
It integrates the standard library macro surface with compiler target-feature tables. The x86 section notes alignment with `X86_ALLOWED_FEATURES` ordering.

## Risks
Feature names can drift between stdarch, rustc target feature lists, and runtime detection implementations. A removed, renamed, or unsupported feature string would fail compilation on that target.

## Test/Build Signals
Compile success for the active architecture is the main signal; runtime output is informational. Target cfg gates ensure only relevant macro families compile.
