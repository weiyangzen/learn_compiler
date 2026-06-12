# Research: sources/rust/src/tools/clippy/clippy_lints/src/assertions_on_result_states.rs

## Purpose
This file implements `ASSERTIONS_ON_RESULT_STATES`, warning on `assert!(r.is_ok())` and `assert!(r.is_err())` when direct unwrap-style calls would produce better panic output.

## Important APIs/Data Structures
The pass is declared with `declare_lint_pass!`. Helper `type_suitable_to_unwrap` requires the opposite payload type to implement `Debug` and not be unit or never.

## Control Flow
`check_expr` finds plain `assert!` macro calls with the default panic message, identifies method calls on `Result`, checks ownership/copy constraints to avoid moving a value still needed later, and chooses `unwrap` or `unwrap_err`. It builds context-aware suggestions, adding semicolons or braces depending on the parent HIR node.

## Dependencies
It depends on Clippy macro helpers, diagnostics, source snippets, `MaybeDef`, result-path helpers, type utilities, local usage analysis, rustc HIR nodes, and rustc type APIs.

## Integration Points
The lint runs after type checking and relies on macro diagnostics and `Result` diagnostic items.

## Risks
Suggestion correctness depends on ownership, `Copy`, and parent expression context. It intentionally skips custom panic messages and unsuitable payload types.

## Test/Build Signals
Tests should cover `is_ok`, `is_err`, borrowed and moved results, values used later, custom assert messages, non-`Debug` payloads, and expression-position suggestions.
