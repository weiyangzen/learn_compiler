# Research: sources/rust/src/tools/miri/tests/pass/shims/aarch64/intrinsics-aarch64-crc32.rs

## Purpose
Exercises architecture-specific intrinsic shims so Miri can interpret selected target intrinsics. The source is 61 line(s) long and contains 25 assertion site(s), 3 unsafe marker(s), 0 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `main`, `test_crc32_standard`, `test_crc32c_castagnoli`. The notable runtime/API surface is standard Rust expressions, assertions, and Miri execution semantics. Important call sites or helper names include `is_aarch64_feature_detected`, `test_crc32_standard`, `test_crc32c_castagnoli`, `target_feature`, `__crc32b`, `__crc32h`, `__crc32w`, `__crc32d`, `__crc32cb`, `__crc32ch`, `__crc32cw`, `__crc32cd`; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 25 assertion site(s) encode the expected result; 3 unsafe marker(s) isolate operations that Miri must validate. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::arch::aarch64::*`, `std::arch::is_aarch64_feature_detected`. attributes: `target_feature(enable = "crc")`. test directives: `only-target: aarch64`, `compile-flags: -C target-feature=+crc`. runtime/library surface: standard library; target-feature gating. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri shim pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. Header directives influence scheduling, target filtering, or command-line options for that runner. It also connects standard-library calls to Miri shim implementations rather than the host process directly. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
unsafe operations make the expected result sensitive to aliasing, alignment, initialization, and pointer-provenance rules. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
all runtime assertions pass under Miri; compiletest honors the listed directives and flags; shimmed standard-library calls complete without unsupported-operation diagnostics; Miri reports no undefined-behavior diagnostic for the unsafe sections. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
