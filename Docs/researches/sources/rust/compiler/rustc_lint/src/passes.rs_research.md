# Research: sources/rust/compiler/rustc_lint/src/passes.rs

## Purpose

`passes.rs` defines the common pass traits and pass-combining macros used by `rustc_lint`. It is infrastructure, not a specific lint: it declares the callback surface for early and late lint passes and supplies compile-time combined pass wrappers.

## Important APIs and Data Structures

Key exported macros are `late_lint_methods!`, `early_lint_methods!`, `declare_combined_late_lint_pass!`, `declare_combined_early_lint_pass!`, and helper expansion macros. The central traits are `LateLintPass<'tcx>` and `EarlyLintPass`, both extending `rustc_session::lint::LintPass` and providing default no-op `check_*` methods. It also defines `EarlyLintPassObject` and `LateLintPassObject<'tcx>` boxed trait object aliases.

## Control Flow

The method-list macros feed trait declarations and combined-pass implementations. Each declared callback has a default empty body. Combined-pass macros generate a struct containing individual pass fields, a constructor, lint collection, and callback forwarding methods that call the same callback on each contained pass in order.

## Dependencies

It depends on `rustc_session::lint::LintPass`, `HardwiredLints`, local `EarlyContext` and `LateContext`, and many AST/HIR node types referenced in callback signatures.

## Integration Points

All listed lint passes implement either `EarlyLintPass` or `LateLintPass` from this file. Driver code can treat them uniformly or combine them through generated forwarding implementations.

## Risks

Changing callback signatures affects every lint pass. Adding a callback requires updating method lists and traversal integration elsewhere. Combined-pass forwarding order can matter when passes keep state, such as body-depth tracking.

## Test/Build Signals

Build is the strongest signal: signature mismatches fail widely. Tests indirectly exercise callback dispatch through all lint UI tests and any combined pass construction.
