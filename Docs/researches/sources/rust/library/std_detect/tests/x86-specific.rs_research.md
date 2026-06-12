# Research: sources/rust/library/std_detect/tests/x86-specific.rs

## Purpose
This test file provides x86/x86_64-specific runtime smoke coverage for `is_x86_feature_detected!`, including modern, legacy, and deprecated feature names.

## Important APIs/Data Structures
- `is_x86_feature_detected!`: the only macro under test.
- Feature gates: `stdarch_internal`, `x86_amx_intrinsics`, `xop_target_feature`, and `movrs_target_feature`.
- Tests: `dump` prints current values for a broad set of x86 feature strings; `x86_deprecated` checks deprecated AVX-512 alias names under `#[allow(deprecated)]`.

## Control Flow
The entire file is compiled only for `target_arch = "x86"` or `"x86_64"`. The `dump` test sequentially prints feature-detection results for AES, SSE, AVX, AVX-512, AMX, APX-adjacent, Key Locker, and vendor-specific features. The deprecated test prints old aliases to ensure compatibility remains.

## Dependencies
The test imports `std_detect` macros and relies on the x86 detection backend in `src/detect/os/x86.rs`. It also depends on the test harness and unstable feature gates required for newer x86 features.

## Integration Points
This is the direct test consumer for the CPUID/XCR0 mapping in the x86 detector. Its feature list mirrors many internal `Feature` variants and helps ensure macro string names stay wired to detection bits.

## Risks
The test does not assert expected booleans, so it can miss wrong CPUID bit mapping if execution still succeeds. It can catch missing macro names, feature-gate issues, and detector crashes. Deprecated alias coverage must remain aligned with deprecation policy or warnings can become test failures under stricter lint settings.

## Test/Build Signals
On x86 CI targets, successful execution demonstrates that all listed feature names compile and query without panic. The stdarch CI scripts add `-D warnings`, and x86 runs also manipulate target features in `ci/run.sh`, so macro or lint regressions surface quickly.
