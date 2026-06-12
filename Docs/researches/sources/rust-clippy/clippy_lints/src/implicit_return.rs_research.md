# Research: sources/rust-clippy/clippy_lints/src/implicit_return.rs

## Purpose

`implicit_return.rs` is a restriction lint that requires explicit `return` statements for final non-unit function expressions and equivalent loop breaks.

## Important APIs/Data Structures

The pass is `ImplicitReturn`. Key helpers are `lint_return`, `lint_break`, `LintLocation`, `get_call_site`, and recursive `lint_implicit_returns` over HIR expressions.

## Control Flow

`check_fn` skips closures with default return, unit or never return types, external macro contexts, and proc-macro-origin expressions. It unwraps async function or async closure bodies when needed, then recursively follows final expressions through blocks, if/else, matches, loops, and awaits. It inserts `return` at final expression spans or changes target loop `break expr` to `return expr` when appropriate, using call-site spans for macro-origin child expressions.

## Dependencies

Dependencies include HIR function/body/expression nodes, async body helpers, await desugaring, expression visitors without closures, source-context walking, snippet helpers, lint context macro checks, and type information for never expressions.

## Integration Points

This lint integrates as a standalone late function pass and is intentionally style-restrictive rather than idiomatic Rust guidance.

## Risks

Risk is high around macros, async lowering, divergent expressions, loops with breaks, and branch recursion. The `LintLocation` state prevents duplicate or misplaced parent suggestions, while call-site span handling avoids editing macro internals when possible.

## Test/Build Signals

Tests should cover simple final expressions, if/else, match arms, loops with `break`, awaits, async fns/closures, unit and never returns, explicit returns, macros/proc macros, closures, and suggestion spans.
