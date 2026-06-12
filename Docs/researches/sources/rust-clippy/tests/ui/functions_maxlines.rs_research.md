# Research: sources/rust-clippy/tests/ui/functions_maxlines.rs

## Purpose
This UI test exercises `clippy::unused_unit`, `clippy::missing_safety_doc`, `clippy::too_many_lines` coverage for functions maxlines scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::unused_unit, clippy::missing_safety_doc, clippy::too_many_lines
- Functions: good_lines, bad_lines, main
- Structs: Foo
- Impl blocks: Foo
- API families used: format!/println!/write! family, numeric casts/arithmetic

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Most examples are not intended to execute meaningfully; they compile to expose Clippy diagnostics and non-diagnostics.

## Dependencies
- Crate attributes: #![allow(clippy::unused_unit, clippy::missing_safety_doc)]; #![warn(clippy::too_many_lines)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::unused_unit, clippy::missing_safety_doc, clippy::too_many_lines, allowing the harness to run the focused scenario without external setup.

## Risks
- Unsafe or raw-pointer cases are present; preserving type and ownership semantics matters more than cosmetic rewrites.

## Test/Build Signals
- Source size: 278 lines, 8703 bytes.
- Lint levels are declared with crate attributes, including #![allow(clippy::unused_unit, clippy::missing_safety_doc)]; #![warn(clippy::too_many_lines)].
- No source-side expectation comments were detected; expected output is implied by the active lint attributes and code patterns.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
