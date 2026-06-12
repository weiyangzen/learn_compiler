# Research: sources/rust-clippy/tests/ui/formatting.rs

## Purpose
This UI test exercises `clippy::if_same_then_else`, `clippy::deref_addrof`, `clippy::nonminimal_bool` coverage for formatting scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::if_same_then_else, clippy::deref_addrof, clippy::nonminimal_bool
- Functions: foo, main
- API families used: numeric casts/arithmetic

## Control Flow
- Entry/driver functions include foo, main, which group positive and negative lint examples.
- Branching constructs are part of the fixture and distinguish lintable cases from accepted control-flow variants.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![allow(clippy::if_same_then_else)]; #![allow(clippy::deref_addrof)]; #![allow(clippy::nonminimal_bool)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::if_same_then_else, clippy::deref_addrof, clippy::nonminimal_bool, allowing the harness to run the focused scenario without external setup.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 88 lines, 1364 bytes.
- Lint levels are declared with crate attributes, including #![allow(clippy::if_same_then_else)]; #![allow(clippy::deref_addrof)]; #![allow(clippy::nonminimal_bool)].
- Inline comments mark expected behavior, including: those are ok:; don't lint for bin op without unary equiv; issue 3244; issue 3396; don't lint if the indentation suggests not to; lint if it doesn't.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
