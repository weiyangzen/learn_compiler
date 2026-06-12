# Research: sources/rust-clippy/tests/ui/items_after_statement.rs

## Purpose
This UI test exercises `clippy::items_after_statements`, `clippy::uninlined_format_args` coverage for items after statement scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::items_after_statements, clippy::uninlined_format_args
- Functions: ok, foo, last, main, mac, say_something, semicolon, new, item_from_macro, allow_attribute
- Structs: S
- Impl blocks: S
- Macros: b, static_assert_size
- API families used: format!/println!/write! family, numeric casts/arithmetic, macros

## Control Flow
- Entry/driver functions include foo, main, which group positive and negative lint examples.
- Macro definitions/invocations exercise expansion boundaries and ensure diagnostics respect generated spans.

## Dependencies
- Crate attributes: #![warn(clippy::items_after_statements)]; #![allow(clippy::uninlined_format_args)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::items_after_statements, clippy::uninlined_format_args, allowing the harness to run the focused scenario without external setup.

## Risks
- Macro expansion and span hygiene are part of the expected behavior; diagnostics should avoid inappropriate machine suggestions inside generated code.

## Test/Build Signals
- Source size: 75 lines, 1245 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::items_after_statements)]; #![allow(clippy::uninlined_format_args)].
- Inline comments mark expected behavior, including: do not lint this, because it needs to be after `a`.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
