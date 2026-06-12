# Research: sources/rust/compiler/rustc_expand/src/base.rs

## Purpose

`base.rs` defines the shared expansion interface for `rustc_expand`. It is the contract layer between the macro expansion driver, macro implementations, resolver, diagnostics, lint buffering, module-loading state, and AST fragments. The file does not drive expansion itself; instead it supplies the data structures and traits used by `expand.rs`, `build.rs`, procedural macro plumbing, and macro-by-example expansion.

## Important APIs/Data Structures

- `Annotatable` wraps AST nodes that can carry attributes and therefore can be targets of attribute or derive expansion. It provides span lookup, attribute visitation, token conversion for token-based macros, visitor dispatch, and typed `expect_*` extractors.
- `ExpandResult<T, U>` represents either `Ready(T)` or `Retry(U)`, allowing expansion to postpone when resolver state is indeterminate.
- `MultiItemModifier`, `BangProcMacro`, `AttrProcMacro`, `TTMacroExpander`, and `GlobDelegationExpander` are the callable interfaces for derive/attribute, bang, legacy token-tree, and glob delegation expanders.
- `MacResult` abstracts a macro expansion result that can be materialized as different AST fragment kinds. `MacEager` is the common eager implementation, and `DummyResult` provides recovery fragments after errors.
- `SyntaxExtensionKind` enumerates macro forms: `MacroRules`, token-based `Bang`/`Attr`, legacy AST-based forms, derives, inert attributes, and glob delegation.
- `SyntaxExtension` stores a lowered macro definition plus metadata such as stability, helper attributes, edition, builtin name, internal-unstable and unsafe allowances, `local_inner_macros`, debug-info collapse, and hidden-backtrace behavior.
- `ResolverExpand` is the expansion-time resolver API. It supplies node ids, macro resolution, import resolution, derive resolution, `$crate` handling, proc-macro declarations, cfg-stripped item recording, glob delegation metadata, registered tools, and impl-trait naming.
- `ModuleData`, `ExpansionData`, and `ExtCtxt` carry current module path, file stack, expansion id/depth, directory ownership, lint node id, trace state, force mode, macro stats, and buffered lints.
- `resolve_path()` resolves include-like relative paths against the macro call site's source file and normalizes absolute Windows verbatim paths.

## Control Flow

Macro infrastructure usually starts with an `ExtCtxt` created by `ExtCtxt::new()`. The context holds the session, expansion config, resolver, lint store, current expansion data, and mutable bookkeeping used throughout macro expansion. Callers obtain a `MacroExpander` through `expander()` or `monotonic_expander()`; `base.rs` only constructs that driver.

When resolver resolves a macro invocation, it returns an `Arc<SyntaxExtension>`. `SyntaxExtension::macro_kinds()` tells the driver what invocation positions it supports. `SyntaxExtensionKind::as_legacy_bang()` and `as_attr()` bridge `macro_rules` and legacy expanders into common expansion paths.

The expansion driver invokes the appropriate trait object. A bang proc macro returns a `TokenStream`; a legacy bang returns a `MacResult`; an attribute or derive modifier returns `Vec<Annotatable>`; glob delegation may return suffixes or `Retry(())`. Expansion failures can be represented with `DummyResult` so later compiler phases can continue with empty item lists, wildcard patterns, tuple expressions/types, or dummy crates.

`SyntaxExtension::new()` converts HIR-parsed attributes on macro definitions into expansion metadata. It reads internal stability/unsafe attributes, `macro_export(local_inner_macros)`, builtin macro metadata, deprecation, collapse-debug-info policy, and backtrace hiding. `SyntaxExtension::expn_data()` converts that metadata into `ExpnData` for hygiene and diagnostics.

`ExtCtxt` also owns trace-macro output. Expansion code records expansions by span, and `trace_macros_diag()` emits accumulated notes. `macro_error_and_trace_macros_diag()` increments the macro error count before flushing trace output.

## Dependencies

This file depends heavily on `rustc_ast` for AST nodes, tokens, attributes, visitors, and node ids; `rustc_span` for spans, hygiene, editions, expansion ids, and symbols; `rustc_session` and `rustc_errors` for sessions, diagnostics, and early lints; `rustc_hir` for macro kinds, attributes, stability, deprecation, and cfg entries; `rustc_feature` for enabled features; and local modules `errors`, `expand`, `mbe::macro_rules`, `module`, and `stats`.

## Integration Points

- `expand.rs` consumes `Annotatable`, `MacResult`, `SyntaxExtensionKind`, `ResolverExpand`, `ExpansionData`, and `ExtCtxt` to collect, resolve, expand, and splice macro invocations.
- `build.rs` extends `ExtCtxt` with AST construction helpers.
- `config.rs` and `expand.rs` use `ResolverExpand::append_stripped_cfg_item()` and registered tool access for cfg stripping and attribute parsing.
- `mbe::macro_rules` implements macro_rules expanders that satisfy the legacy/token-based expansion interfaces.
- `module` integration is through `ModuleData`, `DirOwnership`, and path resolution for out-of-line modules.
- Diagnostics use `errors::*`, trace-macro buffering, and `hide_backtrace`/`collapse_debuginfo` metadata.

## Risks

- `Annotatable::to_tokens()` intentionally panics for AST forms that token-based macros should not receive. New annotatable variants must be wired through `expand.rs` collection and token conversion carefully.
- `MacResult` methods are consuming; choosing the wrong `make_*` method loses the result and can produce wrong-fragment diagnostics or panics.
- `DummyResult` can mask earlier failures enough to keep compilation moving; downstream code must preserve the original `ErrorGuaranteed` where possible.
- `SyntaxExtension::new()` encodes compiler-private attribute policy. Changes to stability, builtin macro, or debug-info attributes can alter hygiene and diagnostics globally.
- `ResolverExpand` is broad and stateful. Expansion correctness depends on resolver implementations honoring retry semantics and placeholder visitation order.
- `resolve_path()` uses the source call site intentionally, so include-like macros are unhygienic with respect to filesystem location.

## Test/Build Signals

- Build-time coverage comes from compiling `rustc_expand` and all crates that implement `ResolverExpand`, `LintStoreExpand`, and macro expander traits.
- UI tests for wrong-fragment macro expansion, recursion-limit diagnostics, inert attributes, `trace_macros`, `local_inner_macros`, builtin macro metadata, and include path errors exercise this API layer.
- Incremental and resolver tests are important because `ExpansionData`, placeholder node ids, and parent module information are consumed by resolver.
- Windows path tests should cover `resolve_path()` normalization for verbatim absolute paths and relative path failures in non-file sources.
