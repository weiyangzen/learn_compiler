# Research: sources/rust/src/tools/miri/tests/pass/intrinsics/integer.rs

## Purpose
Validates integer intrinsic semantics under Miri, including bit counts, byte swaps, unchecked arithmetic, exact division, and funnel shifts. The source is 150 line(s) long and contains 198 assertion site(s), 1 unsafe marker(s), 0 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `main`. The notable runtime/API surface is unstable intrinsic imports. Important call sites or helper names include `feature`, `ctpop`, `ctlz`, `ctlz_nonzero`, `cttz`, `cttz_nonzero`, `bswap`, `exact_div`, `unchecked_div`, `unchecked_rem`, `unchecked_add`, `unchecked_sub`, `unchecked_mul`, `unchecked_funnel_shl`, `unchecked_funnel_shr`; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 198 assertion site(s) encode the expected result; 1 unsafe marker(s) isolate operations that Miri must validate. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::intrinsics::*`. attributes: `feature(core_intrinsics, funnel_shifts)`. runtime/library surface: standard library. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri intrinsic pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. It connects rustc intrinsic lowering to the corresponding Miri intrinsic implementation. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
unsafe operations make the expected result sensitive to aliasing, alignment, initialization, and pointer-provenance rules. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
all runtime assertions pass under Miri; Miri reports no undefined-behavior diagnostic for the unsafe sections. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
