# Research: sources/rust/compiler/rustc_expand/src/config.rs

## Purpose

`config.rs` implements early feature collection and conditional-compilation stripping. It evaluates `#[cfg]` and `#[cfg_attr]`, removes AST nodes that do not belong to the active configuration, expands cfg-generated attributes, and optionally rewrites attached token streams for derive macro input.

## Important APIs/Data Structures

- `StripUnconfigured<'a>` is the cfg-stripping worker. It stores the `Session`, optional enabled `Features`, whether attached tokens should be configured, and the lint node id used for diagnostics.
- `features(sess, krate_attrs, crate_name)` parses crate-level `#![feature(...)]` attributes and fills a `Features` value.
- `pre_configure_attrs(sess, attrs)` expands and filters crate attributes before the full feature set exists.
- `attr_into_trace()` converts a real cfg/cfg_attr attribute into a trace attribute whose tokens are hidden from token-based proc macros.
- `configure!` is a helper macro that returns a default visitor value when a node is stripped.
- `StripUnconfigured::configure()` processes cfg attributes on any `HasAttrs + HasTokens` node and optionally configures attached tokens.
- `expand_cfg_attr()`, `process_cfg_attr()`, `cfg_true()`, `in_cfg()`, and `configure_expr()` are the core evaluation and rewrite operations.
- `parse_cfg_old()` preserves older rustdoc-facing cfg parsing behavior.

## Control Flow

Feature collection begins with `features()`. It parses the crate-level `feature` attribute, rejects removed features, records accepted language features, enforces `-Z allow-features`, records unstable language features, treats unknown names as library features for later validation, and marks internal feature usage for non-stdlib crates.

Cfg stripping starts with `StripUnconfigured::configure()`. The node's `cfg_attr` attributes are expanded through `process_cfg_attrs()`, then `in_cfg()` checks all `#[cfg]` predicates. If they are true, the node is retained and `try_configure_tokens()` may rewrite attached tokens. If any cfg is false, the node is removed by returning `None`.

`expand_cfg_attr()` parses a single `cfg_attr`, emits a trace placeholder, warns when it contains no expanded attributes, evaluates its predicate, and either returns only the trace attribute or returns the trace attribute plus expanded attributes. Recursive processing handles nested `cfg_attr`. `expand_cfg_attr_item()` preserves the source `#`, optional `!`, and bracket delimiter tokens from the original attribute, then constructs a normal attribute from the parsed item. It explicitly rejects `crate_type` and `crate_name` inside cfg_attr.

Token configuration is limited to derive input. `configure_tokens()` walks `AttrTokenStream` trees, processes `AttrsTarget` entries, removes targets with false cfg, expands cfg_attr on token-attached attributes, and recurses through delimited token trees.

Expression handling is stricter. `configure_expr()` emits feature errors for expression attributes when `stmt_expr_attributes` is unavailable, rejects attempts to cfg-remove expressions in unsupported positions, then expands cfg_attr and configured tokens.

## Dependencies

The file depends on `rustc_ast` attributes, token streams, and token trees; `rustc_attr_parsing` for cfg and feature attribute parsing/evaluation; `rustc_feature` for accepted, removed, and unstable feature tables; `rustc_session` and `rustc_errors` for diagnostics and lints; `rustc_hir::Target` and parsed attribute kinds; and local diagnostics from `crate::errors`.

## Integration Points

- `expand.rs` invokes cfg stripping while collecting macro invocations and uses trace attributes for diagnostics and lints.
- Crate setup uses `features()` and `pre_configure_attrs()` before full expansion.
- Derive macro expansion depends on `config_tokens` behavior so token-based derive input observes cfg-stripped content.
- Lint buffering integrates with `UNUSED_ATTRIBUTES` for empty cfg_attr and expression doc-comment guidance.
- Resolver integration in `expand.rs` records identifiers stripped by false cfg, using the reason produced by cfg evaluation.

## Risks

- Token-stream cfg expansion is intentionally separate from AST cfg expansion and only used for derive input. Applying it more broadly could change what proc macros observe.
- Trace attributes must remain hidden from token-based proc macros; otherwise cfg implementation details could become observable.
- `expand_cfg_attr_item()` reconstructs token trees from original attribute syntax. Changes to attribute token representation can break this preservation logic.
- Invalid cfg parsing often falls back to "true" to avoid cascading removals after emitting diagnostics; consumers must not treat that as proof the predicate is semantically valid.
- Expression cfg removal is limited. New AST positions need explicit handling to avoid silently removing required syntax.
- Feature collection treats unknown features as library features, so later validation must still run.

## Test/Build Signals

- UI tests for `cfg`, nested `cfg_attr`, false cfg stripping, cfg diagnostics, and forbidden `crate_name`/`crate_type` in cfg_attr exercise this file.
- Feature-gate tests for removed features, accepted features, unstable features, unknown library features, and `-Z allow-features` validate `features()`.
- Derive proc-macro tests with cfg-stripped fields/items validate `configure_tokens()`.
- Expression attribute tests, especially doc comments and cfg on expressions, validate `maybe_emit_expr_attr_err()` and `RemoveExprNotSupported`.
- Rustdoc compatibility tests still cover `parse_cfg_old()`.
