# Research: sources/rust/src/tools/rustfmt/tests/writemode/source/json.rs

## Purpose

This writemode fixture exercises the same single-line function formatting cases as the checkstyle fixture, but with rustfmt JSON emission enabled.

## Important APIs and Data Structures

The key APIs are the `rustfmt-fn_single_line: true` and `rustfmt-emit_mode: json` directives. Syntax coverage includes compactable and non-compactable functions, comments, long names, macros, trait items, malformed spacing, return types, and where clauses.

## Control Flow

Rustfmt formats the file and emits machine-readable JSON change data. The source items are placeholders whose role is to drive formatting decisions and JSON report structure.

## Dependencies

Dependencies are rustfmt's parser, single-line function formatter, JSON output mode, and writemode comparison harness. The file deliberately avoids depending on type resolution.

## Integration Points

It integrates with rustfmt's writemode tests for consumers that parse JSON diagnostics or diffs. It provides a direct counterpart to the checkstyle emit-mode fixture.

## Risks

The primary risk is desynchronizing this fixture from related emit-mode fixtures in a way that masks backend-specific regressions. Another risk is changing source text without updating expected JSON output.

## Test and Build Signals

The test signal is the rustfmt writemode JSON fixture comparison. A failure usually indicates either formatter output drift or JSON schema/content changes.
