# Research: sources/rust/src/tools/clippy/tests/ui/equatable_if_let_const_cmp.rs

## Purpose
This Clippy UI test fixture targets `if let` comparisons better written as equality checks, equal operands in comparisons or arithmetic. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `issue15376`, `eq`. enums: `ConstEq`. impls: `const PartialEq for ConstEq`.

## Control Flow
Helper/test functions such as `issue15376` isolate individual trigger shapes. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass. Branching constructs provide type/context variation and ensure diagnostics are attached to the intended expression arms.

## Dependencies
`feature(const_trait_impl)`, `feature(const_cmp)`. Lints explicitly involved include `equatable_if_let`, `eq_op`.

## Integration Points
Lint configuration is declared through `warn(clippy::equatable_if_let)`, `allow(clippy::eq_op)`. Expected diagnostics are embedded with compiletest `//~` annotations (2 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Nightly feature gates make the fixture sensitive to Rust feature stabilization or syntax changes.

## Test/Build Signals
The strongest build signal is the presence of 2 expected diagnostic marker lines.

## Source Notes
The fixture has 24 source lines and 715 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
