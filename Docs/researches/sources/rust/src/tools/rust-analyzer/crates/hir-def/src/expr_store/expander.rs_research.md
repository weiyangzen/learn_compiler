# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/expr_store/expander.rs

## Purpose

This file provides macro expansion utilities for expression/body lowering. `Expander` tracks the current file, span map, AST id map, hygiene context, recursion depth, and recursion limit while entering and exiting macro expansion files.

## Important APIs/Data Structures

- `Expander<'db>` stores the current `HirFileId`, `SpanMap`, `AstIdMap`, recursion depth, and recursion limit.
- `Expander::new` initializes expansion state for a file and def map.
- `ctx_for_range` and `hygiene_for_range` derive syntax context and comparison-oriented `HygieneId` from source ranges.
- `is_cfg_enabled` delegates cfg checking to `AttrFlags::is_cfg_enabled_for`.
- `enter_expand` resolves a syntactic macro call and enters its parsed expansion.
- `enter_expand_id` enters an already-known `MacroCallId`.
- `exit` restores the previous file/span/AST context using a `Mark`.
- `within_limit` centralizes recursion-limit checks, expansion parsing, context swapping, and error propagation.
- `Mark<'db>` is the restoration token with a `DropBomb` to enforce proper exit.

## Control Flow

`new` reads the recursion limit from the `DefMap`, clamping it in tests to avoid debug stack overflows. During lowering, callers ask `enter_expand` to expand an `ast::MacroCall`. It wraps the call in the current file, derives `ExpandTo` from the call site, builds an `AstId`, converts the path to `ModPath` with span contexts, then calls `macro_call_as_call_id`. Resolution failures are surfaced as `UnresolvedMacro`; malformed invocations become `ExpandError`s.

Both `enter_expand` and `enter_expand_id` pass through `within_limit`. If a previous expansion in the same tree overflowed, `within_limit` returns no expansion to avoid exponential work. If the current depth exceeds the limit, it marks recursion as overflowed and returns a `RecursionOverflow` error at the macro argument location. Otherwise it parses the macro expansion, casts it to the requested AST type, increments depth, swaps the expander into the expansion file/span/AST context, and returns a `Mark`.

The caller must later call `exit(mark)`, which restores the previous context, decrements or resets recursion depth as appropriate, and defuses the drop bomb.

## Dependencies

The file depends on `hir_expand` macro call, expansion result, span map, eager callback, AST id, and lookup APIs; `base_db::Crate`; `cfg::CfgOptions`; `syntax::ast`; `span::{AstIdMap, SyntaxContext}`; `drop_bomb`; crate-local `macro_call_as_call_id`, `MacroId`, `UnresolvedMacro`, `DefMap`, `AttrFlags`, and `HygieneId`.

## Integration Points

- Expression lowering uses `Expander` to lower macro-expanded expressions while preserving source context and hygiene.
- Diagnostics receive `ExpandError` or `UnresolvedMacro` information from `enter_expand`.
- `hygiene_for_range` feeds `ExpressionStore` identifier hygiene maps.
- `is_cfg_enabled` connects lowering-time cfg filtering to the same attribute logic used elsewhere.
- Eager macro callbacks are passed through to `macro_call_as_call_id`.

## Risks

- Forgetting to call `exit` leaves the expander in the expansion file; the `DropBomb` catches dropped marks but still indicates a serious control-flow bug.
- Recursion depth uses `u32::MAX` as a sentinel for overflow, so depth mutation must preserve that invariant.
- Expansion parsing casts to the requested AST type and may return `None`; callers must handle macros that expand to the wrong syntactic category.
- Test-only recursion-limit clamping can hide very deep expansion behavior that only appears outside tests.
- Hygiene differs between real and expansion span maps; callers must not assume root hygiene for macro-expanded identifiers.

## Test/Build Signals

There are no local tests. The code references coverage markers for recursion overflow paths. Behavioral validation is indirect through body lowering, macro expansion, unresolved macro diagnostics, recursion-limit tests, cfg-disabled code tests, and hygiene-sensitive name resolution tests.
