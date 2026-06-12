# Research: sources/rust/src/tools/rustfmt/src/skip.rs

## Purpose
This file tracks `rustfmt::skip` directives for macros and attributes and provides helpers to recognize skip attributes.

## Important APIs/data structures
`SkipContext` contains macro and attribute skip name contexts. `SkipNameContext` is either `All` or a set of skipped names. `is_skip_attr` recognizes valid `rustfmt::skip`, `rustfmt::skip::macros`, and `rustfmt::skip::attributes` paths.

## Control flow
`SkipContext::update_with_attrs` extracts skipped macro and attribute names from attributes. `SkipNameContext::update` merges contexts, preserving `All` as dominant. `get_skip_names` scans normal attributes matching the requested skip path and collects identifiers from their meta lists.

## Dependencies
It depends on rustc AST attributes and `rustc_ast_pretty::pprust` for path-to-string conversion.

## Integration points
`RewriteContext` carries `SkipContext`, and formatter modules consult it to skip configured macros or attributes. Attribute utilities use `is_skip_attr` to detect rustfmt control attributes.

## Risks
Path comparison is string-based because rustc path equality is not suitable for multi-segment paths here. Non-identifier meta entries are ignored, and malformed skip directives may not be reported.

## Test/build signals
Signals include formatting tests for `#[rustfmt::skip]`, macro skip lists, attribute skip lists, nested skip contexts, and skip-all behavior.
