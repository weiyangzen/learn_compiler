# Research: sources/rust/src/tools/miri/tests/pass/loop-break-value.rs

## Purpose
Exercises loop lowering, break values, and repeated control-flow execution under Miri. The source is 125 line(s) long and contains 14 assertion site(s), 0 unsafe marker(s), 20 loop keyword occurrence(s), and 1 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `never_returns`, `main`. The notable runtime/API surface is standard Rust expressions, assertions, and Miri execution semantics. Important call sites or helper names include `feature`, `allow`, `never_returns`, `default`, `from`, `len`, `into`, `break`; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 14 assertion site(s) encode the expected result; 20 loop keyword occurrence(s) drive repeated interpreter steps; 1 match expression(s) cover pattern or enum-sensitive control flow; 5 explicit panic path(s) exercise unwind behavior. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
no explicit `use` imports beyond the prelude. attributes: `feature(never_type)`, `allow(unreachable_code)`, `allow(unused)`. runtime/library surface: default Rust runtime plus the Miri test harness. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri general pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
panic assertions can change when panic strategy, payload type, or diagnostic formatting changes; pointer behavior is sensitive to strict-provenance and exposed-address semantics. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
all runtime assertions pass under Miri. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
