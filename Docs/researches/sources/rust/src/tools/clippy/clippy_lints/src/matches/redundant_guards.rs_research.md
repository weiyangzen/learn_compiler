# Research: sources/rust/src/tools/clippy/clippy_lints/src/matches/redundant_guards.rs

## Purpose
Detects match guards that merely restate pattern information and suggests moving the condition into the pattern, typically via nested patterns or literal equality patterns.

## Important APIs/Data Structures
Exports `check`. Important helpers parse `matches!` guards, equality guards, path/binding relationships, and replacement text; the module is gated by MSRV for pattern syntax support.

## Control Flow
For each arm with a guard, it checks whether the guard compares or matches a variable bound by the arm pattern. If the variable can be substituted into the pattern and the needed pattern form is MSRV-compatible, it builds a replacement arm pattern and emits a simplification diagnostic.

## Dependencies
Uses HIR pattern/expression inspection, `clippy_utils` source snippets and MSRV helpers, rustc spans, and the `REDUNDANT_GUARDS` lint declared in `mod.rs`.

## Integration Points
Invoked for normal matches after cfg and macro-expansion filtering. It is intentionally later than broad match classification lints so it only rewrites arms already considered safe for normal source suggestions.

## Risks
The main risk is changing semantics when guard expressions have side effects, when bindings shadow names, or when or-pattern/MSRV support is insufficient. Suggestions must avoid patterns that break exhaustiveness or borrow behavior.

## Test/Build Signals
UI tests should cover `matches!` guards, equality guards, nested options/results, shadowed identifiers, guards with side effects that must not lint, and old MSRV settings.
