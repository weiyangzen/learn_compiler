# Research: sources/rust/compiler/rustc_resolve/src/macros.rs

## Purpose

`macros.rs` implements the resolver side of macro expansion. It provides the `ResolverExpand` trait implementation consumed by `rustc_expand`, resolves bang, derive, attribute, and glob-delegation macro invocations, registers macro definitions, handles derive helper attributes, validates macro resolutions after expansion, and emits macro-specific lints and diagnostics.

## Important APIs and Data Structures

- `MacroRulesDecl<'ra>` records a `macro_rules!` declaration, its parent macro-rules scope, normalized identifier key, and original identifier span.
- `MacroRulesScope<'ra>` represents textual macro-rules scopes: empty root scope, definition scope, or invocation scope that can later be updated after expansion.
- `MacroRulesScopeRef<'ra>` is an arena reference to a `CacheCell<MacroRulesScope<'ra>>`, allowing invocation scope cells to be rewritten in place.
- `sub_namespace_match` filters macro namespace candidates by required macro kind.
- `registered_tools` and `registered_tools_ast` parse `#![register_tool]` and add predefined tools such as `clippy`, `rustfmt`, `diagnostic`, `miri`, and `rust_analyzer`.
- `ResolverExpand for Resolver` is the public integration surface for the expander: node ID allocation, invocation parent lookup, fragment integration, macro registration, macro invocation resolution, derive resolution, cfg-accessible checks, proc macro tracking, stripped cfg tracking, and glob delegation support.

## Control Flow

During expansion, `resolve_macro_invocation` determines the invocation kind, reconstructs the `ParentScope`, handles eager expansion fallback, detects derives and inner attributes, and calls `smart_resolve_macro_path`. If resolution succeeds, it writes expansion data with the macro definition ID and definition scope.

`smart_resolve_macro_path` wraps lower-level resolution with recovery. It returns dummy extensions for unresolved or wrong-kind macros, checks generic arguments in macro paths, rejects reserved `rustc*` attributes, validates macro kind compatibility, checks feature stability and deprecation, reports unknown `diagnostic::...` attributes, and handles glob delegation as a trait-like macro source.

`resolve_macro_or_delegation_path` handles both multi-segment and single-segment paths. It applies the `local_inner_macros` `$crate` rewrite for eligible bang macros, calls normal path or scope-set resolution, records speculative results for later finalization, rejects imported non-macro attributes, and builds synthetic glob-delegation extensions when resolving a trait target.

`finalize_macro_resolutions` re-resolves all recorded macro paths after expansion and import resolution have completed. It checks consistency against initial speculative results, emits unresolved macro diagnostics and suggestions, lints legacy derive-helper fallback, and finalizes builtin attribute resolutions.

`resolve_derives` blocks container expansion until all derives resolve, collects helper attributes, tracks whether any derive is builtin `Copy`, and propagates that information for derive-generated code.

## Dependencies

This file depends on `rustc_expand` for expansion traits, invocations, fragments, and syntax extensions; `rustc_ast` and `rustc_ast_pretty` for AST paths and diagnostics; `rustc_attr_parsing` for `register_tool`; `rustc_hir` and `rustc_middle` for definitions, stability, and type context; `rustc_session` for lints and feature gates; and `rustc_span` for hygiene, macro kinds, editions, and spans. It calls local resolver APIs from `lib.rs`, definition collection, import metadata, diagnostics, and error types.

## Integration Points

The core integration point is the `ResolverExpand` implementation. `rustc_expand` calls it before and after macro expansion, while the rest of `rustc_resolve` consumes the recorded macro resolution traces during `resolve_crate`. Definition collection integrates expanded AST fragments into resolver module structures. Lint buffering connects unused macros, unused macro rules, legacy derive helpers, out-of-scope macro calls, and unknown diagnostic attributes to the compiler lint system.

## Risks

Macro resolution is intentionally two-phase and partially speculative; if recorded initial results and final results diverge without a diagnostic, the compiler reports a delayed bug. Textual `macro_rules!` scoping depends on mutable scope cells and expansion order. Derive helper attributes and `Copy` derive tracking have compatibility and ordering hacks. `local_inner_macros`, `$crate`, proc-macro same-crate checks, and non-macro attribute import rejection are historical compatibility points. Glob delegation waits for neighboring macros, so changes can cause expansion deadlocks or premature generated methods.

## Test and Build Signals

Build signals include successful `rustc_resolve` and `rustc_expand` integration. Test signals include macro UI suites for `macro_rules!` textual scope, macro 2.0 hygiene, derives and helper attributes, proc macro same-crate errors, builtin macro replacement, custom inner attributes, `cfg_accessible`, `macro_accessible`, unused macro lints, diagnostic attributes, and glob delegation. A healthy run has no inconsistent macro resolution delayed bugs.
