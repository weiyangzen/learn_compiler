# Research: sources/rust/src/tools/miri/tests/pass/shims/aarch64/intrinsics-aarch64-neon.rs

## Purpose
Exercises architecture-specific intrinsic shims so Miri can interpret selected target intrinsics. The source is 159 line(s) long and contains 21 assertion site(s), 7 unsafe marker(s), 0 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `main`, `test_vpmaxq_u8`, `test_tbl1_v16i8_basic`, `test_vpadd`, `test_vpaddl`. The notable runtime/API surface is transmutation. Important call sites or helper names include `is_aarch64_feature_detected`, `test_vpmaxq_u8`, `test_tbl1_v16i8_basic`, `test_vpadd`, `test_vpaddl`, `target_feature`, `vld1q_u8`, `as_ptr`, `vst1q_u8`, `as_mut_ptr`, `vpmaxq_u8`, `test_vpmaxq_u8_is_unsigned`, `vqtbl1q_u8`, `transmute`, `indices`, `vld1_s8`, `wrapping_add`, `vst1_s8`, and 28 more; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 21 assertion site(s) encode the expected result; 7 unsafe marker(s) isolate operations that Miri must validate. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::arch::aarch64::*`, `std::arch::is_aarch64_feature_detected`, `std::mem::transmute`. attributes: `target_feature(enable = "neon")`. test directives: `only-target: aarch64`, `compile-flags: -C target-feature=+neon`. runtime/library surface: standard library; stdarch intrinsics; target-feature gating. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri shim pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. Header directives influence scheduling, target filtering, or command-line options for that runner. It also connects standard-library calls to Miri shim implementations rather than the host process directly. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
unsafe operations make the expected result sensitive to aliasing, alignment, initialization, and pointer-provenance rules; layout and initialization assumptions must continue to match Rust validity rules; pointer behavior is sensitive to strict-provenance and exposed-address semantics. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
all runtime assertions pass under Miri; compiletest honors the listed directives and flags; shimmed standard-library calls complete without unsupported-operation diagnostics; Miri reports no undefined-behavior diagnostic for the unsafe sections. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
