# Research: sources/rust/src/tools/clippy/tests/ui/deref_addrof_double_trigger.rs

## Purpose
This Clippy UI test fixture targets immediate dereference-of-address patterns. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission.

## Dependencies
None visible in the fixture. Lints explicitly involved include `deref_addrof`.

## Integration Points
Compiletest directives: `//@no-rustfix: this test can't work with run-rustfix because it needs two passes of test+fix`. Lint configuration is declared through `warn(clippy::deref_addrof)`. Expected diagnostics are embedded with compiletest `//~` annotations (3 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Rustfix applicability is intentionally constrained; changing suggestions can invalidate the fixture even when lint detection still works.

## Test/Build Signals
`//@no-rustfix` disables automatic fix verification for cases requiring multiple passes or intentionally unstable suggestions. The strongest build signal is the presence of 3 expected diagnostic marker lines.

## Source Notes
The fixture has 26 source lines and 656 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
