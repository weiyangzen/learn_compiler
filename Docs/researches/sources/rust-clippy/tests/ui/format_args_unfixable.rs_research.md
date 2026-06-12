# Research: sources/rust-clippy/tests/ui/format_args_unfixable.rs

## Purpose
This UI test exercises `clippy::format_in_format_args`, `clippy::to_string_in_format_args`, `clippy::assertions_on_constants`, `clippy::eq_op` coverage for format args unfixable scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::format_in_format_args, clippy::to_string_in_format_args, clippy::assertions_on_constants, clippy::eq_op, clippy::uninlined_format_args, clippy::format_args
- Functions: main, test2, user_format
- Macros: my_macro, my_other_macro, _internal, my_println2, my_println2_args, usr_println
- API families used: format!/println!/write! family, numeric casts/arithmetic, path/io APIs, macros

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Macro definitions/invocations exercise expansion boundaries and ensure diagnostics respect generated spans.
- Branching constructs are part of the fixture and distinguish lintable cases from accepted control-flow variants.

## Dependencies
- Crate attributes: #![warn(clippy::format_in_format_args, clippy::to_string_in_format_args)]; #![allow(unused)]; #![allow(clippy::assertions_on_constants, clippy::eq_op, clippy::uninlined_format_args)]
- Imports: std::io::{Error, Write, stdout}; std::ops::Deref; std::panic::Location

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::format_in_format_args, clippy::to_string_in_format_args, clippy::assertions_on_constants, clippy::eq_op, clippy::uninlined_format_args, clippy::format_args, allowing the harness to run the focused scenario without external setup.

## Risks
- Marked as an unfixable UI case; suggestion applicability and span selection are intentionally fragile.
- Macro expansion and span hygiene are part of the expected behavior; diagnostics should avoid inappropriate machine suggestions inside generated code.

## Test/Build Signals
- Source size: 171 lines, 5302 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::format_in_format_args, clippy::to_string_in_format_args)]; #![allow(unused)]; #![allow(clippy::assertions_on_constants, clippy::eq_op, clippy::uninlined_format_args)].
- Inline comments mark expected behavior, including: here be dragons, do not enter (or lint); None of these should be linted without the config change.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
