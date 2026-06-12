# Research: sources/rust/src/tools/clippy/clippy_lints/src/single_option_map.rs

## Purpose

Implements the nursery `SINGLE_OPTION_MAP` lint, warning when a function takes an `Option` argument and its body only maps over that argument as the outermost returned expression.

## Important APIs/Data Structures

The pass is stateless and uses `FnKind`, `FnDecl`, HIR body expressions, `peel_blocks`, `ExprKind::MethodCall`, `Res::Local`, and diagnostic items for `Option` and `map`.

## Control Flow

`check_fn` only considers item functions and methods with explicit return types. It peels block wrappers, looks for `<local option>.map(arg)` as the body, confirms the receiver type is `Option`, and avoids cases where the closure simply forwards to another function or method with local arguments. Remaining cases get a help diagnostic advising moving `.map` to the caller or an `_opt` function.

## Dependencies

Depends on HIR type checking, method-call names, basic resolution, and Clippy diagnostic helpers. It does not inspect call sites or ownership beyond the body expression.

## Integration Points

As a late lint, it integrates with function body analysis after type information is available. It complements API-shape lints by pointing at functions that may not need to traffic in `Option`.

## Risks

It is heuristic and may flag intentionally option-preserving APIs. The closure exemptions are narrow, and complex forwarding forms may still lint. The lint does not generate a code rewrite because changing function signatures affects callers.

## Test/Build Signals

Tests should cover item functions, methods, implicit returns through blocks, explicit non-Option returns, closure bodies that transform versus forward, non-local receivers, and function bodies that are not outermost `.map` calls.
