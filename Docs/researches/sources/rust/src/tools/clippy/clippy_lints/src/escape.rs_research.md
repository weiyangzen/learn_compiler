# Research: sources/rust/src/tools/clippy/clippy_lints/src/escape.rs

## Purpose
Implements `BOXED_LOCAL`, a performance lint that finds `Box<T>` parameters or locals where the box does not escape and an unboxed value could be used.

## Important APIs/Data Structures
`BoxedLocal` stores the configured `too_large_for_stack` threshold. `EscapeDelegate` implements rustc's `ExprUseVisitor` `Delegate`, tracking candidate HIR ids in a set and removing them when consumed or borrowed.

## Control Flow
`check_fn` skips non-Rust ABI functions and trait impl methods. It records trait `Self` when checking trait methods, runs `ExprUseVisitor` over the body, and emits a lint for remaining boxed candidates. The delegate adds candidates on argument mutation when the type is a non-trait `Box<T>` and not too large for stack, then removes candidates when they are consumed or borrowed.

## Dependencies
Uses `clippy_config::Conf`, `ExprUseVisitor`, MIR fake-read hooks, rustc layout queries, HIR nodes, `DefKind`, `TraitRef`, and `LayoutOf`.

## Integration Points
Runs as a late function lint. The threshold comes from Clippy configuration and stack-size policy.

## Risks
Escape analysis is conservative and has FIXME notes around `swap_remove`. Trait `self: Box<Self>`, closure arguments, large boxed types, and trait-object boxes are intentionally skipped.

## Test/Build Signals
Tests should cover boxed parameters that escape through move/borrow, non-escaping boxes, trait impl exemptions, closure parameters, large boxed types above threshold, trait object boxes, and non-Rust ABI functions.
