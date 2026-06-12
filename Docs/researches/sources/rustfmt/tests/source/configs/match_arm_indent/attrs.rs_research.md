# Research: sources/rustfmt/tests/source/configs/match_arm_indent/attrs.rs

## Purpose

This file is a rustfmt configuration fixture for indentation of match arms, guards, nested patterns, and attributes. The path encodes `match_arm_indent` with scenario `attrs`. In-file directives include `rustfmt-match_arm_indent: false`.

## Important APIs and Data Structures

Visible Rust surfaces include functions: `single_oneline`, `single_multiline`, `multiple`; attributes: `cfg(sslv2)`, `cfg(TLSv1)`, `cfg(sslv23)`, `attr`.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture. The directory name and leading directives supply the option-specific scenario for this run.

## Dependencies

The fixture depends on rustfmt configuration parsing, conditional compilation attributes, comment and doc-comment rewriting. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for comments, closures, match arms, attributes, cfg gates.

## Risks

Key risks are misinterpreting option-specific expected formatting; dropping, moving, or over-wrapping comments; changing cfg-gated item association.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure. Leading directives: `rustfmt-match_arm_indent: false`
