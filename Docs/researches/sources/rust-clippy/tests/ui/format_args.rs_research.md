# Research: sources/rust-clippy/tests/ui/format_args.rs

## Purpose
This UI test exercises `clippy::to_string_in_format_args`, `clippy::assertions_on_constants`, `clippy::double_parens`, `clippy::eq_op` coverage for format args scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::to_string_in_format_args, clippy::assertions_on_constants, clippy::double_parens, clippy::eq_op, clippy::print_literal, clippy::uninlined_format_args, clippy::to_string_trait_impl
- Functions: to_string, deref, fmt, main, issue8643, print_substring
- Structs: Somewhere, X, Y, Z, A, Foo
- Impl blocks: ToString for Somewhere, Deref for X, Deref for Y<'a>, Deref for Z, std::fmt::Display for Z, std::fmt::Display for A, std::fmt::Debug for Foo
- Macros: my_macro, my_other_macro
- API families used: format!/println!/write! family, numeric casts/arithmetic, path/io APIs, macros

## Control Flow
- Entry/driver functions include main, issue8643, which group positive and negative lint examples.
- Macro definitions/invocations exercise expansion boundaries and ensure diagnostics respect generated spans.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![warn(clippy::to_string_in_format_args)]; #![allow(unused)]; #![allow(; #![allow(dead_code)]; #![allow(dead_code)]
- Imports: std::io::{Write, stdout}; std::ops::Deref; std::panic::Location; std::path::Path

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::to_string_in_format_args, clippy::assertions_on_constants, clippy::double_parens, clippy::eq_op, clippy::print_literal, clippy::uninlined_format_args, clippy::to_string_trait_impl, allowing the harness to run the focused scenario without external setup.
- Module declarations such as issue_8855, issue_9256, issue14952 define local integration boundaries for item ordering and name resolution.

## Risks
- Macro expansion and span hygiene are part of the expected behavior; diagnostics should avoid inappropriate machine suggestions inside generated code.

## Test/Build Signals
- Source size: 204 lines, 5700 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::to_string_in_format_args)]; #![allow(unused)]; #![allow(; #![allow(dead_code)]; #![allow(dead_code)].
- Inline comments mark expected behavior, including: here be dragons, do not enter (or lint); https://github.com/rust-lang/rust-clippy/issues/7903; https://github.com/rust-lang/rust-clippy/issues/8855; https://github.com/rust-lang/rust-clippy/issues/9256.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
