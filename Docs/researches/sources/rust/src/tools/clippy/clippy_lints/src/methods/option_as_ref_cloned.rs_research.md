# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/option_as_ref_cloned.rs

## Purpose
This helper implements `OPTION_AS_REF_CLONED`, warning when an `Option` is cloned through `.as_ref().cloned()` or `.as_mut().cloned()` instead of cloning the `Option` directly.

## Important APIs/Data Structures
- `check(cx, cloned_ident_span, as_ref_method, as_ref_recv, as_ref_ident_span)` is the entry point.
- The receiver type before `.as_ref()`/`.as_mut()` is checked as an `Option` after peeling references.
- `span_lint_and_sugg` replaces the method-name range from `as_ref`/`as_mut` through `cloned` with `clone`.

## Control Flow
The check inspects the original receiver of `.as_ref()` or `.as_mut()`. If its peeled type is `Option`, it emits a diagnostic over the combined method-name span and suggests `clone`, turning `.as_ref().cloned()` or `.as_mut().cloned()` into `.clone()`.

## Dependencies
Dependencies are minimal: Clippy diagnostics, `MaybeDef` for diagnostic item matching, the `Option` symbol, HIR expressions, spans, symbols, and `LateContext`.

## Integration Points
`mod.rs` invokes this helper in the zero-argument `.cloned()` branch when the receiver is a zero-argument `.as_ref()` or `.as_mut()` method call. The dispatcher supplies both method-name spans so the replacement covers the chain segment.

## Risks
The lint assumes direct `Option` cloning is equivalent and clearer. It only triggers for the recognized method-chain shape and `Option` receiver, so custom `as_ref`/`cloned` combinations are filtered by type. The suggestion is `MachineApplicable` because it only replaces method names in a fixed chain.

## Test/Build Signals
Tests should cover `&Option<T>.as_ref().cloned()`, `Option<T>.as_mut().cloned()`, non-`Option` chains, nested references, and formatting around the method chain. Build signals include diagnostic item matching and span joining via `as_ref_ident_span.to(cloned_ident_span)`.

