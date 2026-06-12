# Research: sources/rustfmt/tests/source/configs/indent_style/block_call.rs

## Purpose

This file is a rustfmt configuration fixture for visual versus block indentation. The path encodes `indent_style` with scenario `block_call`. In-file directives include `rustfmt-indent_style: Block`.

## Important APIs and Data Structures

Visible Rust surfaces include functions: `main`, `map_pixel_to_coords`, `issue1420`, `query`, `future_rayon_wait_1_thread`, `foo`, `issue1581`, `issue1651`; macros: `try!`, `assert_eq!`, `debug_assert_eq!`, `try_opt!`; imports: `std::sync::mpsc::channel`.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture. The directory name and leading directives supply the option-specific scenario for this run.

## Dependencies

The fixture depends on rustfmt configuration parsing, Rust use-tree syntax, comment and doc-comment rewriting. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for comments, imports, closures, method chains, raw identifiers or strings.

## Risks

Key risks are misinterpreting option-specific expected formatting; dropping, moving, or over-wrapping comments; changing import grouping or comment ownership.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure. Leading directives: `rustfmt-indent_style: Block`
