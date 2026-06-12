# Research: sources/rust/src/tools/clippy/tests/ui/empty_loop_intrinsic.rs

## Purpose
This Clippy UI test fixture targets empty infinite loops. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission.

## Dependencies
`feature(intrinsics)`, `feature(rustc_attrs)`. Lints explicitly involved include `empty_loop`.

## Integration Points
Compiletest directives: `//@check-pass`. Lint configuration is declared through `warn(clippy::empty_loop)`. It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Nightly feature gates make the fixture sensitive to Rust feature stabilization or syntax changes. Documentation parsing depends on Markdown and rustdoc interpretation, so whitespace and link syntax are semantically important.

## Test/Build Signals
`//@ check-pass` means the fixture must compile cleanly while still exercising non-diagnostic paths.

## Source Notes
The fixture has 13 source lines and 247 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
