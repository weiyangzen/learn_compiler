# Research: sources/rust/src/tools/miri/tests/pass/shims/x86/intrinsics-x86-adx.rs

## Purpose
Exercises architecture-specific intrinsic shims so Miri can interpret selected target intrinsics. The source is 63 line(s) long and contains 17 assertion site(s), 4 unsafe marker(s), 4 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `main`. The notable runtime/API surface is standard Rust expressions, assertions, and Miri execution semantics. Important call sites or helper names include `any`, `adc`, `_addcarryx_u32`, `_addcarryx_u64`, `is_x86_feature_detected`; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 17 assertion site(s) encode the expected result; 4 unsafe marker(s) isolate operations that Miri must validate; 4 loop keyword occurrence(s) drive repeated interpreter steps. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
no explicit `use` imports beyond the prelude. attributes: `cfg(any(target_arch = "x86", target_arch = "x86_64"))`, `cfg(target_arch = "x86")`, `cfg(target_arch = "x86_64")`. test directives: `only-target: x86_64 i686`, `compile-flags: -C target-feature=+adx`. runtime/library surface: core library; conditional compilation. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri shim pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. Header directives influence scheduling, target filtering, or command-line options for that runner. It also connects standard-library calls to Miri shim implementations rather than the host process directly. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
unsafe operations make the expected result sensitive to aliasing, alignment, initialization, and pointer-provenance rules. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
all runtime assertions pass under Miri; compiletest honors the listed directives and flags; shimmed standard-library calls complete without unsupported-operation diagnostics; Miri reports no undefined-behavior diagnostic for the unsafe sections. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
