# Research: sources/rust/compiler/rustc_ast_passes/src/ast_validation.rs

## Purpose

This file implements the main AST validation pass for parsed Rust crates. It rejects or lints syntactic constructs that are valid enough to parse but invalid for the language model before HIR lowering. The pass checks item placement, function signatures, generic parameter ordering, extern-block rules, safety markers, ABI restrictions, associated item constraints, trait and impl contexts, and several edition-sensitive rules.

## Important APIs/Data Structures

- `AstValidator<'a>` is the stateful visitor. It stores `Session`, `Features`, current extern-module context, current trait/impl context, proc-macro detection state, `impl Trait` nesting state, tilde-const disallow reasons, lint node state, sdylib-interface mode, and a mutable `LintBuffer`.
- `SelfSemantic` records whether a function context permits a `self` parameter.
- `TraitOrImpl` records whether traversal is inside a trait, trait impl, or inherent impl, and exposes `constness()`.
- `AllowDefault` and `AllowFinal` encode context-sensitive permission for `default` and `final`.
- `check_crate(sess, features, krate, is_sdylib_interface, lints) -> bool` is the public entry point and returns whether proc-macro declarations were seen.
- Helper methods such as `check_fn_decl`, `check_extern_fn_signature`, `check_c_variadic_type`, `check_defaultness`, `check_type_alias_where_clause_location`, and `visit_ty_common` implement focused validation rules.
- Free functions `validate_generic_param_order` and `deny_equality_constraints` handle generic parameter ordering and rejected equality predicates in `where` clauses.

## Control Flow

`check_crate` builds an `AstValidator` with crate-root defaults and calls `visit::walk_crate`. The visitor then dispatches through overridden `Visitor` methods.

`visit_item` is the largest dispatcher. It records proc-macro attributes, updates lint context, then validates item-specific rules. Impl items set `TraitOrImpl` state before walking associated items. Foreign modules set extern safety and ABI state before walking their contents. Traits and trait aliases set tilde-const context around generics and supertraits. Structs, unions, consts, statics, type aliases, modules, and free functions each receive shape-specific checks before normal traversal resumes.

`visit_foreign_item` validates bodylessness, headers, ASCII names, extern type restrictions, safety, ABI signature restrictions, and `#[track_caller]` ABI requirements.

`visit_generics` enforces default-parameter placement, parameter ordering, nested lifetime binder restrictions, and rejects equality predicates through `deny_equality_constraints`. `visit_generic_args`, `visit_param_bound`, and `walk_ty` track nested `impl Trait`, `use<...>` precise capturing bounds, negative bounds, trait-object const bounds, and tilde-const placement.

`visit_fn` validates declarations, safety, ABI-specific restrictions, C variadics, incompatible coroutine/const combinations, missing ABI lints/errors, patterns in bodiless functions, and tilde-const context before walking the function body/signature.

## Dependencies

- `rustc_ast` supplies AST nodes and the visitor framework.
- `rustc_ast_pretty::pprust::State` renders AST snippets for diagnostics and suggestions.
- `rustc_attr_parsing::validate_attr` checks attribute syntax.
- `rustc_errors::{DiagCtxtHandle, Diagnostic, LintBuffer}` emits errors and buffers lints.
- `rustc_feature::Features` drives feature-sensitive validation such as lazy type alias behavior.
- `rustc_session` supplies sessions, feature errors, and lint definitions.
- `rustc_abi` and `rustc_target::spec` support ABI parsing and target ABI validation.
- `itertools`, `FxIndexMap`, and `thin_vec` support collection-heavy diagnostics and suggestions.
- `crate::errors` contains the structured diagnostics emitted here.

## Integration Points

This pass runs after parsing and before `rustc_ast_lowering`, guarding lowering from malformed AST constructs such as obsolete auto syntax, invalid equality constraints, unsupported foreign signatures, or dummy types that would break HIR assumptions. It integrates with lint buffering for migration paths, including missing unsafe extern blocks and deprecated where-clause locations. It also integrates with target ABI metadata and language feature state, but leaves explicit feature-gating of many unstable syntaxes to `feature_gate.rs`.

## Risks

The file carries many context flags, so state restoration bugs in helpers like `with_in_trait_or_impl`, `with_in_extern_mod`, `with_tilde_const`, or `with_impl_trait` could cause false diagnostics in later AST subtrees. Diagnostics often build suggestions from spans and pretty-printed AST fragments, so span accuracy and edition behavior are critical. ABI validation is target- and feature-sensitive, making it easy for changes in `ExternAbi`, `AbiMap`, or edition rules to require updates here. Another risk is duplicate responsibility with feature gates: validation should reject structurally invalid code, while feature gates should reject unstable but otherwise valid syntax.

## Test/Build Signals

Strong signals come from rustc UI tests for AST validation diagnostics: invalid visibility, invalid `self`, missing bodies, extern blocks, missing ABI, C variadics, const trait/impl rules, type alias where-clause placement, equality constraints in where clauses, negative bounds, precise-capturing syntax, scalable vectors, and ABI-specific function restrictions. Build signals include successful typechecking of visitor overrides against `rustc_ast::visit::Visitor` and exhaustive handling as AST and ABI enums evolve.
