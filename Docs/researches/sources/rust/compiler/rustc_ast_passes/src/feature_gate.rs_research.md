# Research: sources/rust/compiler/rustc_ast_passes/src/feature_gate.rs

## Purpose

This file implements AST feature-gating after parsing and macro expansion. It rejects unstable syntax, attributes, ABI-adjacent constructs, and feature combinations unless the relevant feature is enabled or the span is internally allowed. It also reports invalid `#![feature]` usage on non-nightly channels and checks incompatible or dependent feature relationships.

## Important APIs/Data Structures

- `check_crate(krate, sess, features)` is the crate-level entry point.
- `check_attribute(attr, sess, features)` gates a single attribute using the same visitor logic.
- `PostExpansionVisitor<'a>` carries `Session` and an explicit `Features` reference.
- Macros `gate!`, `gate_alt!`, and `gate_multi!` encapsulate normal, custom-condition, and multispan feature-gate diagnostics.
- `check_impl_trait` detects unstable `impl Trait` in type aliases and associated types.
- `check_late_bound_lifetime_defs` validates generic parameters in late-bound contexts and reports forbidden bounds or const parameters.
- Helper functions `maybe_stage_features`, `check_incompatible_features`, `check_dependent_features`, `check_new_solver_banned_features`, and `check_features_requiring_new_solver` validate crate-level feature configuration.

## Control Flow

`check_crate` first validates feature-channel and feature-combination rules. It then creates `PostExpansionVisitor` and gates pre-expansion syntax from `sess.psess.gated_spans.spans` via the local `gate_all` macro. Special cases handle related gates such as `associated_const_equality`, `mgca_type_const_syntax`, negative bounds, never patterns, and `yield` syntax. Legacy soft gates still issue warnings for older post-expansion-gated syntax.

After span-based gating, `visit::walk_crate` performs post-expansion AST traversal. `visit_attribute` gates built-in attributes using `BUILTIN_ATTRIBUTE_MAP` and special `#[doc(...)]` forms. `visit_item`, `visit_foreign_item`, `visit_ty`, `visit_expr`, `visit_pat`, `visit_fn`, and `visit_assoc_item` gate constructs that require AST context, including `repr(simd)`, negative impls, specialization, auto traits, trait aliases, decl macros, extern types, never type positions, pattern types, try blocks, f16/f128 suffixes, box patterns, C variadics, associated type defaults, and type-const syntax.

## Dependencies

- `rustc_ast` supplies AST nodes and visitor traversal.
- `rustc_feature::{Features, BUILTIN_ATTRIBUTE_MAP, AttributeGate, BuiltinAttribute}` supplies feature metadata.
- `rustc_session::errors::{feature_err, feature_warn}` emits feature diagnostics.
- `rustc_attr_parsing::AttributeParser` parses crate-level `feature` attributes for non-nightly diagnostics.
- `rustc_hir::attrs::AttributeKind` and `rustc_hir::Attribute` are used for parsed feature attributes.
- `rustc_span::{Span, Symbol, sym}` supplies interned feature names and spans.
- `crate::errors` supplies structured diagnostics for non-nightly features, incompatible features, dependent features, negative bounds, and match arms without bodies.

## Integration Points

The parser records many unstable syntax spans in `sess.psess.gated_spans`; this file consumes those records and converts them into feature diagnostics. The visitor-based gates cover cases where raw spans are insufficient and semantic AST context is needed. This pass complements `ast_validation.rs`: feature gates decide whether unstable syntax is allowed, while validation decides whether parsed syntax is structurally legal. It also coordinates with `rustc_feature` tables for feature compatibility and dependency metadata.

## Risks

The file explicitly warns that new unstable syntax should use pre-expansion gates in `check_crate`, not legacy post-expansion gates. Adding gates in the wrong location can miss macro-expanded cases or produce duplicate diagnostics. Feature aliases and implied features, such as yield syntax being enabled by coroutine-related features, require careful custom handling. Non-nightly feature diagnostics assume that enabled-feature state corresponds to a parsed crate attribute, and the function asserts that an error was emitted.

## Test/Build Signals

Signals include UI tests for every gate path: pre-expansion `gated_spans`, post-expansion visitor gates, soft legacy warnings, feature dependencies, incompatible features, non-nightly `#![feature]`, and special cases like never patterns or negative bounds. Build signals include compile-time consistency with `rustc_feature` symbols, built-in attribute maps, and visitor trait signatures.
