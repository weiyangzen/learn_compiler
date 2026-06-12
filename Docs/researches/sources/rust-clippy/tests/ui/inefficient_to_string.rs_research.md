# Research: sources/rust-clippy/tests/ui/inefficient_to_string.rs

## Purpose
This UI test exercises `clippy::inefficient_to_string`, `clippy::msrv` coverage for inefficient to string scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::inefficient_to_string, clippy::msrv
- Functions: main, sufficient_msrv

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Most examples are not intended to execute meaningfully; they compile to expose Clippy diagnostics and non-diagnostics.

## Dependencies
- Crate attributes: #![deny(clippy::inefficient_to_string)]
- Imports: std::borrow::Cow

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::inefficient_to_string, clippy::msrv, allowing the harness to run the focused scenario without external setup.

## Risks
- MSRV annotations or helper functions make suggestion availability version-dependent.

## Test/Build Signals
- Source size: 44 lines, 1305 bytes.
- Lint levels are declared with crate attributes, including #![deny(clippy::inefficient_to_string)].
- No source-side expectation comments were detected; expected output is implied by the active lint attributes and code patterns.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
