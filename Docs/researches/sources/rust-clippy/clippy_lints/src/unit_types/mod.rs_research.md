# Research: sources/rust-clippy/clippy_lints/src/unit_types/mod.rs

## Purpose
Declares and coordinates the unit-type lint group: `LET_UNIT_VALUE`, `UNIT_ARG`, and `UNIT_CMP`.

## Important APIs/Data Structures
`UnitTypes` stores `FormatArgsStorage`; `new` constructs the pass. Late hooks delegate locals to `let_unit_value`, and expressions to `unit_cmp` then `unit_arg`.

## Control Flow
The pass performs no analysis itself beyond dispatch. It ensures local binding checks have format-argument context and expression checks cover both comparisons and function arguments.

## Dependencies
Depends on sibling modules, Clippy macro format storage, HIR local/expression types, and rustc late lint infrastructure.

## Integration Points
Registered via `impl_lint_pass!` as the entry point for all unit-type lint declarations.

## Risks
Ordering matters: expression lint diagnostics can overlap on semicolon-created unit values. Shared format storage must be consistent with macro collection elsewhere in Clippy.

## Test/Build Signals
Build signal is successful registration and dispatch. Tests should cover each child lint through this pass and ensure no checklist or registration drift among declared lints.
