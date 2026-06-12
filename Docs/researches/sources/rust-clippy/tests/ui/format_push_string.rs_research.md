# Research: sources/rust-clippy/tests/ui/format_push_string.rs

## Purpose
This UI test exercises `clippy::format_push_string` coverage for format push string scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::format_push_string
- Functions: main, foo, bar
- Macros: string
- API families used: format!/println!/write! family, numeric casts/arithmetic, macros

## Control Flow
- Entry/driver functions include main, foo, which group positive and negative lint examples.
- Macro definitions/invocations exercise expansion boundaries and ensure diagnostics respect generated spans.

## Dependencies
- Crate attributes: #![warn(clippy::format_push_string)]
- Imports: std::fmt::Write; std::fmt::Write as _

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::format_push_string, allowing the harness to run the focused scenario without external setup.
- Module declarations such as import_write, push_str, imported_anonymously, imported, imported_anonymously_in_module, imported_in_module define local integration boundaries for item ordering and name resolution.

## Risks
- Macro expansion and span hygiene are part of the expected behavior; diagnostics should avoid inappropriate machine suggestions inside generated code.

## Test/Build Signals
- Source size: 132 lines, 3357 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::format_push_string)].
- No source-side expectation comments were detected; expected output is implied by the active lint attributes and code patterns.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
