# Research: sources/rust-clippy/tests/ui/iter_skip_next_unfixable.rs

## Purpose
This UI test exercises `clippy::iter_skip_next`, `clippy::iter_out_of_bounds` coverage for iter skip next unfixable scenarios. Compiletest directives in the file further constrain how the test is built or compared.

## Important APIs/Data Structures
- Lint targets: clippy::iter_skip_next, clippy::iter_out_of_bounds
- Functions: main, check
- API families used: iterator adapters, collection APIs, numeric casts/arithmetic

## Control Flow
- Entry/driver functions include main, check, which group positive and negative lint examples.
- Branching constructs are part of the fixture and distinguish lintable cases from accepted control-flow variants.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![warn(clippy::iter_skip_next)]; #![allow(dead_code, clippy::iter_out_of_bounds)]
- Compiletest directives: no-rustfix

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::iter_skip_next, clippy::iter_out_of_bounds, allowing the harness to run the focused scenario without external setup.

## Risks
- Marked as an unfixable UI case; suggestion applicability and span selection are intentionally fragile.
- Bounds reasoning is central; false positives can turn safe idioms or macro-generated code into noisy diagnostics.

## Test/Build Signals
- Source size: 23 lines, 724 bytes.
- File-level `//@` directives specify compile flags, revisions, aux crates, or normalization signals: no-rustfix.
- Lint levels are declared with crate attributes, including #![warn(clippy::iter_skip_next)]; #![allow(dead_code, clippy::iter_out_of_bounds)].
- Inline comments mark expected behavior, including: Checks implementation of `ITER_SKIP_NEXT` lint; fix #8128.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
