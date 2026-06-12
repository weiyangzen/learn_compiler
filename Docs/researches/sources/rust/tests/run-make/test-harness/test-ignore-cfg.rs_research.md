# Research: sources/rust/tests/run-make/test-harness/test-ignore-cfg.rs

## Purpose
This Rust source fixture participates in the `test-harness` run-make scenario, providing Rust items, entry points, or crate metadata that the local harness compiles, documents, links, or inspects. The source is 7 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `shouldignore`, `shouldnotignore`.
- Compiler/test-facing attributes include `test`, `cfg_attr(ignorecfg, ignore)`, `cfg_attr(noignorecfg, ignore)`.

## Control Flow
- Control enters through the declared Rust item(s) `shouldignore`, `shouldnotignore`, either from the harness, rustdoc, the linker, doctests, or another listed fixture.
- Test harness or doctest execution can call the annotated/test items when the harness builds with test mode.

## Dependencies
- Compiler behavior is influenced by attributes such as `test`, `cfg_attr(ignorecfg, ignore)`, `cfg_attr(noignorecfg, ignore)`.

## Integration Points
- This file integrates with the `test-harness` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.

## Test/Build Signals
- Successful test-harness execution of `#[test]` items is the relevant signal.
