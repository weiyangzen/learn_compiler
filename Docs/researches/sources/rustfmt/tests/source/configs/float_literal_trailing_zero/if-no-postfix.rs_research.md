# Research: sources/rustfmt/tests/source/configs/float_literal_trailing_zero/if-no-postfix.rs

## Purpose

This file is a rustfmt configuration fixture for normalization of floating-point literal trailing zeroes. The path encodes `float_literal_trailing_zero` with scenario `if-no-postfix`. In-file directives include `rustfmt-float_literal_trailing_zero: IfNoPostfix`.

## Important APIs and Data Structures

Visible Rust surfaces include functions: `float_literals`, `range_bounds`, `method_calls`, `line_wrapping`.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture. The directory name and leading directives supply the option-specific scenario for this run.

## Dependencies

The fixture depends on rustfmt configuration parsing, comment and doc-comment rewriting. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for comments, method chains.

## Risks

Key risks are misinterpreting option-specific expected formatting; dropping, moving, or over-wrapping comments.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure. Leading directives: `rustfmt-float_literal_trailing_zero: IfNoPostfix`
