# Research: sources/rust/src/tools/clippy/tests/ui/eq_op.rs

## Purpose
This Clippy UI test fixture targets equal operands in comparisons or arithmetic, unnecessary double parentheses, identity op. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`, `check_ignore_macro`, `check_nested`, `eq_op_shouldnt_trigger_in_tests`, `eq_op_macros_shouldnt_trigger_in_tests`. structs: `Nested`. macros: `check_if_named_foo`, `bool_macro`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `check_ignore_macro`, `check_nested`, `eq_op_shouldnt_trigger_in_tests`, `eq_op_macros_shouldnt_trigger_in_tests` isolate individual trigger shapes. Macro expansion is part of the flow; the fixture distinguishes spans originating in the test file from spans supplied by helper macros. Branching constructs provide type/context variation and ensure diagnostics are attached to the intended expression arms.

## Dependencies
None visible in the fixture. Lints explicitly involved include `eq_op`, `double_parens`, `identity_op`, `nonminimal_bool`, `suspicious_xor_used_as_pow`.

## Integration Points
Lint configuration is declared through `warn(clippy::eq_op)`, `allow(clippy::double_parens, clippy::identity_op, clippy::nonminimal_bool)`, `allow(clippy::suspicious_xor_used_as_pow)`. Expected diagnostics are embedded with compiletest `//~` annotations (29 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Macro hygiene and expansion spans can move diagnostics or suppress suggestions if the lint starts treating generated code differently. Floating-point examples are sensitive to type inference, literal suffixes, and target-specific formatting of diagnostics.

## Test/Build Signals
The strongest build signal is the presence of 29 expected diagnostic marker lines.

## Source Notes
The fixture has 156 source lines and 2991 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
