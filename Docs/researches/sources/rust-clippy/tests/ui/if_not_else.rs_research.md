# Research: sources/rust-clippy/tests/ui/if_not_else.rs

## Purpose
This UI test exercises `clippy::if_not_else` coverage for if not else scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::if_not_else
- Functions: foo, bla, main, with_comments, with_annotations, issue15924
- API families used: format!/println!/write! family, numeric casts/arithmetic

## Control Flow
- Entry/driver functions include foo, main, with_comments, with_annotations, issue15924, which group positive and negative lint examples.
- Branching constructs are part of the fixture and distinguish lintable cases from accepted control-flow variants.

## Dependencies
- Crate attributes: #![warn(clippy::if_not_else)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::if_not_else, allowing the harness to run the focused scenario without external setup.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 95 lines, 1698 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::if_not_else)].
- Inline comments mark expected behavior, including: bla is false.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
