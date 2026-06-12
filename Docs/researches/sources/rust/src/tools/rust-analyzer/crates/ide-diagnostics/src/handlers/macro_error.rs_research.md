# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/macro_error.rs

## Purpose
This file renders macro expansion diagnostics, macro definition parse errors, disabled attribute expansion diagnostics, and ignored proc-macro diagnostics.

## Important APIs/Data Structures
`macro_error` consumes `hir::MacroError`; `macro_def_error` consumes `hir::MacroDefError`. Diagnostic codes are RA-specific, with severity chosen from the HIR payload for expansion errors and fixed error severity for definition errors.

## Control Flow
`macro_error` maps the provided range through `diagnostics_display_range_for_range`, then emits the HIR message under `d.kind`. `macro_def_error` prefers the macro name range when available and otherwise falls back to the whole node syntax pointer.

## Dependencies
It depends on crate diagnostic types, `DiagnosticsContext`, and HIR macro diagnostic payloads.

## Integration Points
HIR and macro expansion infrastructure produce these errors for built-in macros, macro_rules matching, proc macro configuration, include/env expansion, and syntax errors inside expansions. This renderer preserves those messages for IDE display.

## Risks
Macro range mapping is inherently fragile, especially across eager expansions and included files. One test notes duplicate diagnostics around `OUT_DIR`. Definition errors must choose between name-specific and node-wide ranges.

## Test/Build Signals
Tests cover failing built-in macros, eager macro concat, include files, `OUT_DIR`, registered tools, built-in macro diagnostics, macro_rules leftover tokens, `$crate` in built-ins, macro definition parse errors, expansion syntax errors, include range robustness, and missing-binding regressions.
