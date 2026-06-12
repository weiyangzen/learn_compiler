# Research: sources/rust/src/tools/clippy/tests/ui/endian_bytes.rs

## Purpose
This Clippy UI test fixture targets diverging subexpressions embedded in larger expressions, host endian bytes, little endian bytes. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `host`, `little`, `big`, `host_encourage_little`, `host_encourage_big`, `no_help`, `little_encourage_host`, `little_encourage_big`, `big_encourage_host`, `big_encourage_little`. macros: `fn_body`, `fn_body_smol`.

## Control Flow
Helper/test functions such as `host`, `little`, `big`, `host_encourage_little`, `host_encourage_big`, `no_help`, `little_encourage_host`, `little_encourage_big`, and 2 more isolate individual trigger shapes. Macro expansion is part of the flow; the fixture distinguishes spans originating in the test file from spans supplied by helper macros. Branching constructs provide type/context variation and ensure diagnostics are attached to the intended expression arms.

## Dependencies
None visible in the fixture. Lints explicitly involved include `diverging_sub_expression`, `host_endian_bytes`, `little_endian_bytes`, `big_endian_bytes`, `endian_bytes`.

## Integration Points
Lint configuration is declared through `allow(clippy::diverging_sub_expression)`, `warn(clippy::host_endian_bytes)`, `warn(clippy::little_endian_bytes)`, `warn(clippy::big_endian_bytes)`. Expected diagnostics are embedded with compiletest `//~` annotations (86 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Macro hygiene and expansion spans can move diagnostics or suppress suggestions if the lint starts treating generated code differently. Floating-point examples are sensitive to type inference, literal suffixes, and target-specific formatting of diagnostics.

## Test/Build Signals
The strongest build signal is the presence of 86 expected diagnostic marker lines.

## Source Notes
The fixture has 215 source lines and 6271 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
