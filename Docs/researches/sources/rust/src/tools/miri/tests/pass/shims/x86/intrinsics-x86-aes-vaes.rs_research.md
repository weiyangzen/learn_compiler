# Research: sources/rust/src/tools/miri/tests/pass/shims/x86/intrinsics-x86-aes-vaes.rs

## Purpose
Exercises architecture-specific intrinsic shims so Miri can interpret selected target intrinsics. The source is 282 line(s) long and contains 12 assertion site(s), 21 unsafe marker(s), 10 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `main`, `test_aes`, `test_vaes`, `assert_eq_m128i`. The notable runtime/API surface is transmutation. Important call sites or helper names include `is_x86_feature_detected`, `test_aes`, `test_vaes`, `allow`, `target_feature`, `test_mm_aesdec_si128`, `_mm_set_epi64x`, `_mm_aesdec_si128`, `assert_eq_m128i`, `test_mm_aesdeclast_si128`, `_mm_aesdeclast_si128`, `test_mm_aesenc_si128`, `_mm_aesenc_si128`, `test_mm_aesenclast_si128`, `_mm_aesenclast_si128`, `test_mm_aesimc_si128`, `_mm_aesimc_si128`, `get_a256`, and 22 more; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 12 assertion site(s) encode the expected result; 21 unsafe marker(s) isolate operations that Miri must validate; 10 loop keyword occurrence(s) drive repeated interpreter steps. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `core::mem::transmute`, `std::arch::x86::*`, `std::arch::x86_64::*`. attributes: `cfg(target_arch = "x86")`, `cfg(target_arch = "x86_64")`, `allow(overflowing_literals)`, `target_feature(enable = "aes")`, `target_feature(enable = "vaes,avx512f")`, `target_feature(enable = "avx")`, `target_feature(enable = "vaes")`, `target_feature(enable = "avx512f")`, `track_caller`, `target_feature(enable = "sse2")`. test directives: `only-target: x86_64 i686`, `compile-flags: -C target-feature=+aes,+vaes,+avx512f`. runtime/library surface: standard library; core library; stdarch intrinsics; target-feature gating; conditional compilation. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri shim pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. Header directives influence scheduling, target filtering, or command-line options for that runner. It also connects standard-library calls to Miri shim implementations rather than the host process directly. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
unsafe operations make the expected result sensitive to aliasing, alignment, initialization, and pointer-provenance rules; layout and initialization assumptions must continue to match Rust validity rules. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
all runtime assertions pass under Miri; compiletest honors the listed directives and flags; shimmed standard-library calls complete without unsupported-operation diagnostics; Miri reports no undefined-behavior diagnostic for the unsafe sections. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
