# Research: sources/rust/src/tools/clippy/clippy_lints/src/transmute/mod.rs

## Purpose
Defines the transmute lint module, declares many transmute-related lints, and implements the `Transmute` late lint dispatcher for calls to `mem::transmute`.

## Important APIs/Data Structures
`Transmute` stores MSRV. `extract_struct_field` treats accessible single-field structs as their field type for pointer-related suggestions. The module declares submodules for specialized checks and registers all transmute lints in one `impl_lint_pass!`.

## Control Flow
`check_expr` matches calls resolving to diagnostic item `transmute`, derives source type from argument adjustments and destination type from the call expression, and first runs `useless_transmute`. It then calls specialized checks in priority order, accumulating whether any lint fired. If none fired, it runs `transmutes_expressible_as_ptr_casts`.

## Dependencies
Depends on Clippy config/MSRV, const-context detection, suggestion APIs, rustc HIR call/path matching, typeck adjustments, diagnostic item resolution, and all transmute submodules.

## Integration Points
This is the central integration point for the listed transmute helper files. It determines ordering so broad lints do not mask more specific diagnostics and avoids non-const suggestions in const contexts.

## Risks
Ordering matters: adding or moving checks can change which lint users see. Type adjustments are used only for source type, while destination adjustments are intentionally ignored. Single-field struct extraction can affect pointer-lint behavior.

## Test/Build Signals
Tests should cover dispatcher priority, const contexts, adjusted arguments, single-field pointer wrapper extraction, useless transmute short-circuiting, and fallback pointer-cast checks.
