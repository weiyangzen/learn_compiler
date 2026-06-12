# Research: sources/rust/src/tools/clippy/tests/ui/expect_fun_call.rs

## Purpose
This Clippy UI test fixture targets function calls inside `expect` messages, to string in format args, uninlined format args. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`, `new`, `expect`, `get_string`, `get_static_str`, `get_non_static_str`, `const_evaluable`, `issue16747`. structs: `Foo`. impls: `Foo`. macros: `one`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `new`, `expect`, `get_string`, `get_static_str`, `get_non_static_str`, `const_evaluable`, `issue16747` isolate individual trigger shapes. Macro expansion is part of the flow; the fixture distinguishes spans originating in the test file from spans supplied by helper macros. Branching constructs provide type/context variation and ensure diagnostics are attached to the intended expression arms.

## Dependencies
None visible in the fixture. Lints explicitly involved include `expect_fun_call`, `to_string_in_format_args`, `uninlined_format_args`, `unnecessary_literal_unwrap`.

## Integration Points
Lint configuration is declared through `warn(clippy::expect_fun_call)`, `allow(clippy::to_string_in_format_args,
    clippy::uninlined_format_args,
    clippy::unnecessary_literal_unwrap)`. Expected diagnostics are embedded with compiletest `//~` annotations (18 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Macro hygiene and expansion spans can move diagnostics or suppress suggestions if the lint starts treating generated code differently.

## Test/Build Signals
The strongest build signal is the presence of 18 expected diagnostic marker lines.

## Source Notes
The fixture has 159 source lines and 4103 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
