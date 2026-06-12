# Research: sources/rust/src/tools/clippy/tests/ui/explicit_counter_loop.rs

## Purpose
This Clippy UI test fixture targets manual loop counters, useless vec. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`, `test`, `test2`, `issue16612`, `issue16640`, `add_assign`, `issue_16642`. structs: `Priority`. impls: `core::ops::AddAssign<u8> for Priority`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `test`, `test2`, `issue16612`, `issue16640`, `add_assign`, `issue_16642` isolate individual trigger shapes. Modules `issue_1219`, `issue_3308`, `issue_1670`, `issue_4732`, `issue_4677`, `issue_7920`, `issue_10058`, `issue_13123` group related examples and keep similarly named items from colliding. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass. Branching constructs provide type/context variation and ensure diagnostics are attached to the intended expression arms.

## Dependencies
`use std::hint::black_box`, `core APIs`. Lints explicitly involved include `explicit_counter_loop`, `useless_vec`.

## Integration Points
Compiletest directives: `//@no-rustfix: suggestion does not remove the \`+= 1\``. Lint configuration is declared through `warn(clippy::explicit_counter_loop)`, `allow(clippy::useless_vec)`. Expected diagnostics are embedded with compiletest `//~` annotations (17 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Rustfix applicability is intentionally constrained; changing suggestions can invalidate the fixture even when lint detection still works.

## Test/Build Signals
`//@no-rustfix` disables automatic fix verification for cases requiring multiple passes or intentionally unstable suggestions. The strongest build signal is the presence of 17 expected diagnostic marker lines.

## Source Notes
The fixture has 365 source lines and 7815 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
