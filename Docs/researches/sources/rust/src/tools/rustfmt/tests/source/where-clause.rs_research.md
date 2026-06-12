# Research: sources/rust/src/tools/rustfmt/tests/source/where-clause.rs

## Purpose

This rustfmt fixture covers where-clause layout under `rustfmt-indent_style: Visual`. It mirrors the RFC where-clause cases but focuses on visual indentation behavior for function, trait, struct, and impl signatures.

## Important APIs and Data Structures

The file's important API surface is the rustfmt header directive plus syntax examples: generic functions, trait methods, tuple structs, braced structs, multi-bound trait declarations, HRTB predicates, and associated type predicates. These are inputs to rustfmt's AST and shape calculation, not exported runtime APIs.

## Control Flow

The test harness loads the local configuration comment, formats the file using visual indentation, and compares the generated text with the expected output. The function bodies are inert placeholders used only to give rustfmt complete items.

## Dependencies

Dependencies are rustfmt's configuration parser, parser support for where clauses, and formatting internals for visual indent style. The names inside signatures are deliberately unresolved and have no dependency on external crates.

## Integration Points

The fixture integrates with rustfmt's regression corpus for where-clause formatting and complements `where-clause-rfc.rs` by pinning behavior under a non-default indent style.

## Risks

Risks include losing the configuration comment, normalizing deliberately messy input, or adding examples that require semantic validity. Such changes can alter coverage of visual indentation edge cases.

## Test and Build Signals

The signal is rustfmt source fixture comparison. `cargo test` for rustfmt formatting tests should reveal output drift; `rustc` compilation is not an appropriate signal.
