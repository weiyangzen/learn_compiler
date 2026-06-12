# Research: sources/rust/src/tools/miri/tests/pass/shims/x86/intrinsics-sha.rs

## Purpose
Exercises architecture-specific intrinsic shims so Miri can interpret selected target intrinsics. The source is 263 line(s) long and contains 8 assertion site(s), 8 unsafe marker(s), 8 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `main`, `test_sha256rnds2`, `test_sha256msg1`, `test_sha256msg2`, `set_arr`, `test_sha256`, `schedule`, `digest_blocks`. statics/constants: `K32X4`, `K32`. macros: `rounds4`, `schedule_rounds4`. The notable runtime/API surface is standard Rust expressions, assertions, and Miri execution semantics. Important call sites or helper names include `_mm_set_epi32`, `_mm_add_epi32`, `_mm_sha256rnds2_epu32`, `_mm_shuffle_epi32`, `schedule`, `rounds4`, `is_x86_feature_detected`, `test_sha256rnds2`, `test_sha256msg1`, `test_sha256msg2`, `test_sha256`, `target_feature`, `set_arr`, `_mm_storeu_si128`, `as_mut_ptr`, `cast`, `reverse`, `_mm_sha256msg1_epu32`, and 17 more; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 8 assertion site(s) encode the expected result; 8 unsafe marker(s) isolate operations that Miri must validate; 8 loop keyword occurrence(s) drive repeated interpreter steps. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::arch::x86::*`, `std::arch::x86_64::*`. attributes: `cfg(target_arch = "x86")`, `cfg(target_arch = "x86_64")`, `target_feature(enable = "sha,sse2,ssse3,sse4.1")`, `expect(clippy::cast_ptr_alignment)`, `allow(non_snake_case)`. test directives: `only-target: x86_64 i686`, `compile-flags: -C target-feature=+sha,+sse2,+ssse3,+sse4.1`. runtime/library surface: standard library; target-feature gating; conditional compilation. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri shim pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. Header directives influence scheduling, target filtering, or command-line options for that runner. It also connects standard-library calls to Miri shim implementations rather than the host process directly. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
unsafe operations make the expected result sensitive to aliasing, alignment, initialization, and pointer-provenance rules; panic assertions can change when panic strategy, payload type, or diagnostic formatting changes; pointer behavior is sensitive to strict-provenance and exposed-address semantics. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
all runtime assertions pass under Miri; compiletest honors the listed directives and flags; shimmed standard-library calls complete without unsupported-operation diagnostics; Miri reports no undefined-behavior diagnostic for the unsafe sections. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
