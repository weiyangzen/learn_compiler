# Research: sources/rust/compiler/rustc_lint/src/builtin.rs

## Purpose

`builtin.rs` is the main home for rustc lint passes that can be expressed as AST or HIR visitors rather than being emitted inline by other compiler subsystems. It declares many built-in lints, implements their early or late pass callbacks, and re-exports the hardwired lint definitions from `rustc_session::lint::builtin`.

## Important APIs/Data Structures

The file defines many pass structs through `declare_lint_pass!` or explicit structs such as `MissingDoc`, `EllipsisInclusiveRangePatterns`, `InitError`, and `AsmLabelKind`. Important helper APIs include `has_doc`, `type_implements_negative_copy_modulo_regions`, `TypeAliasBounds::affects_object_lifetime_defaults`, `ShorthandAssocTyCollector`, `is_hexagon_register_span`, and `InvalidNoMangleItems::check_no_mangle_on_generic_fn`. Most diagnostics are typed decorators from `crate::lints`, while the `...` range hard error uses `crate::errors::BuiltinEllipsisInclusiveRangePatterns`.

## Control Flow

The file is organized as independent lint sections. Early passes inspect AST syntax before lowering, for example `WhileTrue`, `UnsafeCode`, `AnonymousParameters`, `UnusedDocComment`, `DoubleNegations`, `KeywordIdents`, `IncompleteInternalFeatures`, and `SpecialModuleName`. Late passes inspect HIR and type information, including `NonShorthandFieldPatterns`, `MissingDoc`, `MissingCopyImplementations`, `MissingDebugImplementations`, `InvalidNoMangleItems`, `MutableTransmutes`, `UnstableFeatures`, `UngatedAsyncFnTrackCaller`, `UnreachablePub`, `TypeAliasBounds`, `TrivialConstraints`, `ExplicitOutlivesRequirements`, `InvalidValue`, `DerefNullPtr`, `AsmLabels`, and `InternalEqTraitMethodImpls`. Each pass filters aggressively, then emits a lint through `EarlyContext` or `LateContext`.

## Dependencies

This file depends on AST and HIR forms from `rustc_ast` and `rustc_hir`, type/layout queries from `rustc_middle::ty`, feature data from `rustc_feature`, trait solving from `rustc_trait_selection`, target inline assembly metadata from `rustc_target`, and lint declaration/registration macros from `rustc_session`.

## Integration Points

New early or late passes declared here must also be connected through lint method lists in `lib.rs`, as noted by the module comment. The lints integrate with `crate::lints` diagnostic structs, `LateContext` query helpers, effective visibility from privacy, feature gating data, and `rustc_session::lint::builtin` definitions. Several lints are edition or future-incompatibility migration mechanisms used by rustfix and cargo fix.

## Risks

The file mixes many unrelated lint domains, so edits risk unintended behavior changes outside the target lint. Suggestion spans are especially fragile around macros, editions, and generated code. Type/layout-based lints such as `InvalidValue`, `MissingCopyImplementations`, `DerefNullPtr`, and `AsmLabels` rely on conservative approximations; relaxing filters can create false positives or ICEs.

## Test/Build Signals

Useful signals are UI tests for individual lint names, rustfix applicability tests for machine-applicable suggestions, edition migration tests, inline assembly target tests, and compiler stage builds that exercise lint registration. Debug assertions in layout-sensitive code also provide sanity checks when running compiler tests with assertions enabled.
