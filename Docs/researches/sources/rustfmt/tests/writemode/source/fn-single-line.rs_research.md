# Research: sources/rustfmt/tests/writemode/source/fn-single-line.rs

## Purpose

This writemode fixture combines `rustfmt-fn_single_line: true` with `rustfmt-emit_mode: checkstyle` to test diagnostics/output shape while single-line function formatting is enabled.

## Important APIs and Data Structures

Important syntax includes expression-body functions, statement-body functions, malformed spacing in function declarations, empty functions, return types, where clauses, nested blocks, match expressions, comments, long names, macros, and default trait methods.

## Control Flow

Rustfmt formats each function candidate, decides whether it can collapse to one line, and emits results through the `checkstyle` writer mode rather than the normal file writer.

## Dependencies

It depends on function formatting, fn-single-line heuristics, comment preservation, trait item formatting, and writemode-specific emit serialization.

## Integration Points

The file integrates with rustfmt writemode tests that validate non-default output formats while exercising the same source transformations.

## Risks

Risks include mismatched behavior between normal and writemode emission, incorrect spans in serialized output, and collapsing functions that contain comments or multiline control flow.

## Test and Build Signals

Signals are writemode fixture outputs for `checkstyle` emission and any rustfmt test failures that compare serialized changes.
