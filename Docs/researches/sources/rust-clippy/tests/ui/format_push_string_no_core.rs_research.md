# Research: sources/rust-clippy/tests/ui/format_push_string_no_core.rs

## Purpose
This UI test exercises `clippy::format_push_string` coverage for format push string no core scenarios. Compiletest directives in the file further constrain how the test is built or compared.

## Important APIs/Data Structures
- Lint targets: clippy::format_push_string
- Functions: foo
- API families used: format!/println!/write! family, numeric casts/arithmetic

## Control Flow
- Entry/driver functions include foo, which group positive and negative lint examples.
- Most examples are not intended to execute meaningfully; they compile to expose Clippy diagnostics and non-diagnostics.

## Dependencies
- Crate attributes: #![warn(clippy::format_push_string)]; #![no_std]; #![feature(no_core)]; #![no_core]
- Imports: alloc::format; alloc::string::String
- Compiletest directives: check-pass
- Uses explicit `extern crate` declarations for auxiliary or constrained-runtime setup.

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::format_push_string, allowing the harness to run the focused scenario without external setup.
- Runtime integration is intentionally constrained through `no_std`/`no_core` attributes and allocator/core imports.

## Risks
- Runs under constrained standard-library availability, so fixes must not assume `std` imports or prelude behavior.

## Test/Build Signals
- Source size: 15 lines, 311 bytes.
- File-level `//@` directives specify compile flags, revisions, aux crates, or normalization signals: check-pass.
- Lint levels are declared with crate attributes, including #![warn(clippy::format_push_string)]; #![no_std]; #![feature(no_core)]; #![no_core].
- No source-side expectation comments were detected; expected output is implied by the active lint attributes and code patterns.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
