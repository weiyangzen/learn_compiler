# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/vis.rs

## Purpose

This file completes paths inside visibility specifiers such as `pub(in path)`. It suggests `in` when missing, nameref keywords for unqualified visibility paths, and parent modules for qualified visibility paths.

## Important APIs/Data Structures

The only entry point is `complete_vis_path(acc, ctx, path_ctx, has_in_token)`.

It uses `PathCompletionCtx`, `Qualified`, resolved HIR modules, and the current `ctx.module` path to root.

## Control Flow

For a qualified module path, it finds the next child module on the path from that module toward the current module and offers it, because visibility paths must name ancestor modules. It also adds `super` based on the qualifier's super-chain length.

For unqualified visibility paths, it offers the `in` snippet if `pub(in ...)` does not already have `in`, then adds nameref keywords such as `crate`, `self`, and `super`. Absolute, type-anchor, unresolved, and non-module qualified paths are ignored.

## Dependencies

The file depends on HIR module path APIs and crate-local completion context and path completion types.

## Integration Points

It is invoked when `PathKind::Vis` is active. The function relies on path analysis to provide `has_in_token` and qualifier resolution.

## Risks

Visibility paths are restricted to ancestor modules, so suggesting arbitrary module scope entries would be incorrect. The `path_to_root` logic must stay aligned with Rust visibility semantics and parser recovery for incomplete `pub(...)` syntax.

## Test/Build Signals

This file has no local test module, but cov marks show expected tests for qualified visibility and `in` keyword completion. Broader visibility completion tests should check `pub($0)`, `pub(in $0)`, `pub(super::$0)`, and ancestor-module paths.
