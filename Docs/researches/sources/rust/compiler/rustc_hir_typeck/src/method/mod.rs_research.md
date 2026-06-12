# Research: sources/rust/compiler/rustc_hir_typeck/src/method/mod.rs

## Purpose

`mod.rs` is the public coordinator for method lookup within `rustc_hir_typeck`. It wires together probing, confirmation, edition-dependent lints, operator method lookup, fully qualified associated value lookup, and diagnostic helper queries. The file defines the shared result and error types used by the `method` submodule.

The module boundary exposes `probe` as `pub(crate)` while keeping `confirm`, `prelude_edition_lints`, and `suggest` private. This makes `mod.rs` the main interface used by the rest of type checking for normal calls such as `receiver.method(...)`, operator dispatch, and `Type::item` resolution.

## Important APIs and Data Structures

- `MethodCallee<'tcx>` is the successful method-call product. It stores the selected function `DefId`, instantiated `GenericArgsRef`, and fully instantiated/normalized `ty::FnSig`.
- `MethodError<'tcx>` captures lookup failures and special cases: no match with diagnostic data, ambiguity, private candidate, illegal `Self: Sized` on trait object, bad return type, and already-reported errors.
- `NoMatchData<'tcx>` carries error-reporting context: static candidates, unsatisfied predicates, out-of-scope traits, a similar candidate, and the lookup mode.
- `CandidateSource` identifies whether a candidate came from an impl or a trait for ambiguity and diagnostics.
- `FnCtxt::lookup_method` is the main dot-call entry point.
- `FnCtxt::lookup_probe` and `lookup_probe_for_diagnostic` delegate to `probe_for_name`.
- `FnCtxt::lookup_method_for_operator` handles overloaded operators through a narrow trait-obligation path rather than the full probe algorithm.
- `FnCtxt::resolve_fully_qualified_call` resolves `Type::item` or `<T>::item` style associated values.
- `TreatNotYetDefinedOpaques` controls how operator lookup treats not-yet-defined opaque types under the next trait solver.

## Control Flow

For a normal method call, `lookup_method` first decides the `ProbeScope`. A pre-resolved method from the path segment becomes `ProbeScope::Single`; otherwise only traits in scope are searched. It then calls `lookup_probe`, emits edition-dependent dot-call lints through `lint_edition_dependent_dot_call`, records trait imports used by the pick, checks stability, and calls `confirm_method`.

If confirmation reports an illegal sized bound, `lookup_method` performs additional diagnostic probes. It may probe with inverted reference mutability to determine whether a mutability mismatch is involved, then probes with `ProbeScope::AllTraits` to find traits that may need importing. It returns `MethodError::IllegalSizedBound` with candidate traits, mutability information, the offending bound span, and the original self expression.

`lookup_method_for_diagnostic` follows the same probe and confirmation shape but uses diagnostic variants that suppress side effects and avoid unstable-name collision linting.

`lookup_method_for_operator` builds a direct trait obligation from the operator trait, `Self`, and optional RHS. If the trait may hold, it finds the named associated function in the trait, instantiates the operator signature, normalizes it, registers predicates and well-formedness obligations, and returns `InferOk<MethodCallee>`.

`resolve_fully_qualified_call` first special-cases enum variants and constructors. Otherwise it probes in `Mode::Path`, emits unstable-name and prelude collision lints, records used imports, checks stability, and returns the associated item kind and def id.

## Dependencies

This file depends on sibling modules:

- `probe` for `Pick`, lookup modes, scopes, and result selection.
- `confirm` through `confirm_method` and diagnostic confirmation methods.
- `prelude_edition_lints` for dot-call and fully-qualified-call future-compat lints.
- `suggest` indirectly through `probe`.

It uses rustc infrastructure from:

- `rustc_hir` for HIR expressions, path segments, ids, and enum constructor metadata.
- `rustc_middle::ty` for types, generic args, predicates, and unnormalized values.
- `rustc_trait_selection::traits` for obligations, normalization, and predicate evaluation.
- `rustc_infer` for `InferOk` and late-bound region instantiation.
- `rustc_errors` and `rustc_span` for diagnostics, spans, identifiers, and symbols.

## Integration Points

The rest of expression type checking enters this module to resolve method calls, overloaded operators, and fully qualified associated values. The returned `MethodCallee` feeds later call checking because it contains the normalized function signature and instantiated args.

The file updates `typeck_results.used_trait_imports` for selected picks, including fully qualified calls. This suppresses misleading unused-import diagnostics for traits that participated in method resolution.

Stability integration happens after a pick is selected and before or during confirmation through `tcx.check_stability` and `Pick::maybe_emit_unstable_name_collision_hint`.

Edition-compatibility integration is delegated to `prelude_edition_lints.rs`, but this file controls when those lints are called: dot calls after probing and fully qualified calls after path-mode probing.

Operator lookup integrates with `check_expr_call` and opaque type handling through `TreatNotYetDefinedOpaques`, especially for `-Znext-solver` behavior.

## Risks

`lookup_method` spans probing, linting, stability, import tracking, and confirmation. Reordering these steps can alter both typeck side effects and user diagnostics. For example, import tracking before confirmation is intentional because even failure paths may need to avoid unused-import noise.

The illegal sized-bound diagnostic path depends on comparing the original pick with follow-up picks using `Pick::differs_from`. If candidate comparison changes, rustc may suggest irrelevant imports or miss useful trait imports.

`lookup_method_for_operator` intentionally performs a narrower search than normal method lookup. Extending it without matching operator-specific assumptions about trait parameters, method generics, and obligations could create inconsistencies between operator expressions and explicit method calls.

`resolve_fully_qualified_call` must preserve enum variant fallback behavior. If a path-mode probe failure stops returning variant constructors, later diagnostics or resolution for enum variants can regress.

Opaque-type handling is explicitly solver-sensitive. Treating not-yet-defined opaques as rigid or infer variables in the wrong context can either reject valid recursive/opaque calls or accept calls that should remain ambiguous.

## Test and Build Signals

Strong signals include rustc UI tests for method lookup success/failure, private method diagnostics, ambiguous method calls, missing trait imports, illegal `Self: Sized` trait object calls, overloaded operators, enum variant `Type::Variant` resolution, fully qualified trait calls, and prelude collision lints.

Because this file is an interface layer, many failures will appear as changed diagnostics rather than type errors. Tests that assert exact suggestions, import usage, and lints are especially relevant.

Build-level failures are likely when trait-selection APIs, HIR path segment structures, stability checking, or `MethodCallee` shape changes.
