# Research: sources/rust/compiler/rustc_lint/src/tests.rs

## Purpose

This file contains unit tests for small helper behavior in `rustc_lint`: parsing tool-qualified lint names and recognizing Hexagon register-span label patterns.

## Important APIs and Data Structures

The tests import `parse_lint_and_tool_name` from `crate::levels` and `is_hexagon_register_span` from `crate::builtin`. They use `rustc_span::create_default_session_globals_then` so symbol interning works inside unit tests, and `Symbol::intern` for expected tool names.

## Control Flow

`parse_lint_no_tool`, `parse_lint_with_tool`, and `parse_lint_multiple_path` each create session globals and assert the parsed optional tool symbol plus lint-name tail. `test_hexagon_register_span_patterns` asserts accepted register span strings such as `r1:0` and `V5:4.w`, then rejects label-like or malformed strings.

## Dependencies

The file depends on the two helper functions under test and the rustc session-global setup required by symbol interning. It does not depend on lint pass traversal.

## Integration Points

These tests are compiled with the crate's unit tests and provide focused coverage for helpers used by lint level parsing and builtin assembly-label diagnostics.

## Risks

The parsing tests cover only simple `::` cases and do not validate every lint attribute input form. The Hexagon pattern tests encode expected syntax directly; changes to accepted register span grammar require updating these assertions.

## Test and Build Signals

Passing unit tests are the direct signal. Broader lint-level parsing and inline assembly label behavior still need integration and UI tests outside this file.
