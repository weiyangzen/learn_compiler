# Research: sources/rust/library/std_detect/tests/cpu-detection.rs

## Purpose
This test file is a cross-architecture smoke test for runtime CPU feature detection. It prints all internal detected features and, for supported target/OS combinations, prints macro results for architecture-specific feature names.

## Important APIs/Data Structures
- `std_detect::detect::features()`: iterated by the `all` test to dump raw feature states.
- Architecture macros: `is_arm_feature_detected!`, `is_aarch64_feature_detected!`, `is_riscv_feature_detected!`, `is_powerpc_feature_detected!`, `is_powerpc64_feature_detected!`, and `is_s390x_feature_detected!`.
- Crate-level feature gates enable `stdarch_internal` and target-specific detection features under `cfg_attr`.

## Control Flow
The unconditional `all` test prints every detected internal feature pair. The rest of the file is a collection of `#[test]` functions gated by `cfg` for architecture and OS combinations. Each gated test calls the relevant macro for a curated set of feature strings and prints the boolean result. The file does not assert expected hardware values because runtime CPU capabilities vary across machines.

## Dependencies
The file depends on the `std_detect` crate on non-x86 architectures listed in the conditional extern crate block. It depends on test harness `println!` and feature-gated macro definitions. It does not import target-specific implementation modules directly.

## Integration Points
This is the visible test consumer of detection implementations such as Windows AArch64 and x86/other architecture detectors. It documents the feature-name spellings that public macros must accept across Linux, Android, BSD, Darwin, Windows, RISC-V, PowerPC, and s390x configurations.

## Risks
Because the tests print instead of assert, they mainly catch compile-time macro availability and gross runtime crashes, not semantic mis-detection. Feature-name drift between macro definitions and these tests will cause compile failures. The long architecture-specific lists can become stale as new features are added or unsupported targets change.

## Test/Build Signals
The signal is target-conditional: each CI target only compiles and runs the tests matching its `cfg`. A successful run proves that the macro accepts the listed names and that detection can execute on that target without panicking or illegal instructions. The Windows AArch64 block specifically exercises the feature set exposed by the Windows AArch64 detector.
