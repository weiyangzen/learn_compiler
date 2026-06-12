# Research: sources/rust/compiler/rustc_lint/src/internal.rs

## Purpose

`internal.rs` defines rustc-internal and compiler-developer lints, mostly under the `rustc::` tool namespace. These lints enforce local compiler coding conventions, query determinism rules, preferred compiler data structures, internal API boundaries, lint-pass authoring patterns, and exhaustiveness expectations for enums marked with rustc-specific attributes.

## Important APIs and Data Structures

- Tool lints include `DEFAULT_HASH_TYPES`, `POTENTIAL_QUERY_INSTABILITY`, `UNTRACKED_QUERY_INFORMATION`, `USAGE_OF_TY_TYKIND`, `USAGE_OF_QUALIFIED_TY`, `NON_GLOB_IMPORT_OF_TYPE_IR_INHERENT`, `USAGE_OF_TYPE_IR_INHERENT`, `USAGE_OF_TYPE_IR_TRAITS`, `DIRECT_USE_OF_RUSTC_TYPE_IR`, `LINT_PASS_IMPL_WITHOUT_MACRO`, `BAD_OPT_ACCESS`, `SPAN_USE_EQ_CTXT`, `SYMBOL_INTERN_STRING_LITERAL`, `IMPLICIT_SYSROOT_CRATE_IMPORT`, `BAD_USE_OF_FIND_ATTR`, and `RUSTC_MUST_MATCH_EXHAUSTIVELY`.
- Pass structs include `DefaultHashTypes`, `QueryStability`, `TyTyKind`, `TypeIr`, `LintPassImpl`, `BadOptAccess`, `SpanUseEqCtxt`, `SymbolInternStringLiteral`, `ImplicitSysrootCrateImport`, `BadUseOfFindAttr`, and `RustcMustMatchExhaustively`.
- Helpers include `has_unstable_into_iter_predicate`, `get_callee_span_generic_args_and_args`, `lint_ty_kind_usage`, `is_ty_or_ty_ctxt`, `gen_args`, `is_span_ctxt_call`, `is_rustc_must_match_exhaustively`, and `pat_is_not_exhaustive_heuristic`.

## Control Flow

Each lint is implemented as a focused early or late pass. Late passes inspect HIR paths, types, expressions, method calls, and item imports using typeck and diagnostic-item resolution. Early passes operate on AST items or macro-expanded AST arms before HIR typing is available.

`DefaultHashTypes` flags actual uses of `HashMap` and `HashSet`, skipping import items. `QueryStability` resolves call instances and warns for functions or `IntoIterator::into_iter` implementations marked with rustc query-instability attributes, and separately warns for untracked query information. `TyTyKind` detects verbose or disallowed `ty::TyKind` and qualified `ty::Ty`/`TyCtxt` forms. `TypeIr` protects `rustc_type_ir` abstraction boundaries across expressions, imports, and paths. `LintPassImpl` checks that `LintPass` implementations come through lint macros. Other passes flag direct option field access, `Span::ctxt()` equality, `Symbol::intern` on string literals, implicit sysroot imports, `find_attr!` patterns containing `AttributeKind`, and non-exhaustive matching on marked enums.

## Dependencies

The file depends on both AST and HIR APIs, type checking, instance resolution, diagnostic items, rustc-specific attributes via `find_attr!`, macro expansion metadata, symbol interning, generic arguments, predicate inspection, and diagnostics from `crate::lints`.

## Integration Points

`lib.rs` registers these passes only when `new_lint_store(internal_lints)` is called with `internal_lints` enabled. The same function groups them into `rustc::internal`, with early passes registered through `register_early_pass`, module late passes through `register_late_mod_pass`, and `RustcMustMatchExhaustively` through `register_late_pass`.

## Risks

These lints encode compiler-internal conventions and may become stale if diagnostic item names, rustc attributes, or preferred APIs change. Several checks depend on syntactic heuristics: `RustcMustMatchExhaustively` is explicitly not full exhaustiveness checking, `TypeIr` import handling depends on path segment shapes, and `LintPassImpl` depends on macro expansion metadata. Query-stability detection must resolve instances correctly to avoid missing unstable iteration paths.

## Test/Build Signals

Build signals include successful compilation under internal-lints mode and registration in `register_internals`. Behavioral tests should exercise each pass on positive and negative examples: default hash type usage versus imports, annotated query APIs, `ty::TyKind` paths, `rustc_type_ir` imports, hand-written lint passes, option field access, span context comparison, literal symbol interning, external `extern crate`, bad `find_attr!` patterns, and exhaustive versus wildcard matches on marked enums.
