# Research: sources/rust-clippy/tests/ui/if_not_else_bittest.rs

## Purpose
This UI test exercises `clippy::if_not_else` coverage for if not else bittest scenarios. Compiletest directives in the file further constrain how the test is built or compared.

## Important APIs/Data Structures
- Lint targets: clippy::if_not_else
- Functions: show_permissions, main
- API families used: format!/println!/write! family

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Branching constructs are part of the fixture and distinguish lintable cases from accepted control-flow variants.

## Dependencies
- Crate attributes: #![deny(clippy::if_not_else)]
- Compiletest directives: check-pass

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::if_not_else, allowing the harness to run the focused scenario without external setup.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 13 lines, 248 bytes.
- File-level `//@` directives specify compile flags, revisions, aux crates, or normalization signals: check-pass.
- Lint levels are declared with crate attributes, including #![deny(clippy::if_not_else)].
- No source-side expectation comments were detected; expected output is implied by the active lint attributes and code patterns.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
