# Research: sources/rust-clippy/tests/ui/if_same_then_else2.rs

## Purpose
This UI test exercises `clippy::if_same_then_else`, `clippy::disallowed_names`, `clippy::collapsible_else_if`, `clippy::equatable_if_let` coverage for if same then else2 scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::if_same_then_else, clippy::disallowed_names, clippy::collapsible_else_if, clippy::equatable_if_let, clippy::collapsible_if, clippy::ifs_same_cond, clippy::needless_ifs, clippy::needless_return, clippy::single_element_loop, clippy::branches_sharing_code
- Functions: if_same_then_else2, main
- API families used: numeric casts/arithmetic

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Branching constructs are part of the fixture and distinguish lintable cases from accepted control-flow variants.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![warn(clippy::if_same_then_else)]; #![allow(

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::if_same_then_else, clippy::disallowed_names, clippy::collapsible_else_if, clippy::equatable_if_let, clippy::collapsible_if, clippy::ifs_same_cond, clippy::needless_ifs, clippy::needless_return, allowing the harness to run the focused scenario without external setup.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 158 lines, 3264 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::if_same_then_else)]; #![allow(.
- Inline comments mark expected behavior, including: False positive `if_same_then_else`: `let (x, y)` vs. `let (y, x)`; see issue #3559.; Issue #7579.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
