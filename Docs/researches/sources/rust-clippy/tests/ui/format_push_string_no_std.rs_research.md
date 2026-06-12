# Research: sources/rust-clippy/tests/ui/format_push_string_no_std.rs

## Purpose
This UI test exercises `clippy::format_push_string` coverage for format push string no std scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::format_push_string
- Functions: foo
- API families used: format!/println!/write! family, numeric casts/arithmetic

## Control Flow
- Entry/driver functions include foo, which group positive and negative lint examples.
- Most examples are not intended to execute meaningfully; they compile to expose Clippy diagnostics and non-diagnostics.

## Dependencies
- Crate attributes: #![warn(clippy::format_push_string)]; #![no_std]
- Imports: alloc::format; alloc::string::String; core::fmt::Write
- Uses explicit `extern crate` declarations for auxiliary or constrained-runtime setup.

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::format_push_string, allowing the harness to run the focused scenario without external setup.
- Runtime integration is intentionally constrained through `no_std`/`no_core` attributes and allocator/core imports.

## Risks
- Runs under constrained standard-library availability, so fixes must not assume `std` imports or prelude behavior.

## Test/Build Signals
- Source size: 15 lines, 344 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::format_push_string)]; #![no_std].
- No source-side expectation comments were detected; expected output is implied by the active lint attributes and code patterns.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
