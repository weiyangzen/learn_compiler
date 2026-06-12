# Research: sources/rust-clippy/clippy_lints/src/operators/mod.rs

## Purpose
Defines the operator lint module, declares lint metadata, owns configuration, and dispatches binary, assignment, unary, and body hooks to operator submodules.

## Important APIs/Data Structures
Key items are `Operators`, `Operators::new`, the `impl_lint_pass!` registration, and the `LateLintPass` implementation. Configuration fields are `arithmetic_context`, `verbose_bit_mask_threshold`, `modulo_arithmetic_allow_comparison_to_zero`, and `msrv`.

## Control Flow
`check_expr` first handles assert equality checks, then dispatches by expression kind. Non-expanded binary expressions run syntax-sensitive checks, while several semantic checks run regardless of expansion. Assignment, assignment-op, unary negation, and body hooks feed specialized submodules.

## Dependencies
Imports all operator submodules, `Conf`, `Msrv`, HIR expression and body types, and rustc lint infrastructure.

## Integration Points
This is the integration hub for operator lints. It declares lint IDs used by submodules and wires configuration values from `Conf` into checks.

## Risks
Dispatch order matters because diagnostics may overlap. Expansion filtering is per-check, so moving calls can change macro behavior and false positives.

## Test/Build Signals
Build signals include successful lint registration and no duplicate lint IDs. Tests should verify representative triggers for each submodule and expansion-gated behavior.
