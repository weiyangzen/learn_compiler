# Research: sources/rust/compiler/rustc_hir_analysis/src/collect/resolve_bound_vars.rs

## Purpose
`resolve_bound_vars.rs` computes the compiler query data that maps HIR lifetime, type, and const parameter references to their semantic binding form. It distinguishes early-bound, late-bound, free, static, and error bindings, records late-bound variable lists for binders, applies trait-object lifetime defaulting, and remaps lifetimes captured by opaque `impl Trait` types into synthetic opaque lifetime parameters.

## Important APIs/Data Structures
- `provide()` installs query providers for `resolve_bound_vars`, `named_variable_map`, `is_late_bound_map`, `object_lifetime_default`, `late_bound_vars_map`, and `opaque_captured_lifetimes`.
- `resolve_bound_vars()` is the owner-level query body. It walks an item, trait item, impl item, foreign item, or crate owner and fills `ResolveBoundVars`.
- `BoundVarContext` is the main HIR visitor. It carries `TyCtxt`, the mutable `ResolveBoundVars`, the current `Scope`, per-parent disambiguators for synthetic definitions, and delayed opaque capture error state.
- `Scope` models nested binding state: normal binders, bodies, object lifetime defaults, supertrait HRTB propagation, trait-ref boundaries, opaque remapping scopes, late-bound capture barriers, and root item context.
- `ResolvedArg` extension methods create early/late bindings, expose the underlying `LocalDefId`, and shift late-bound Debruijn indices when crossing binders.
- `BinderScopeType` distinguishes ordinary binders from concatenating poly-trait-ref binders where nested trait-ref HRTBs share one binder list.
- `opaque_captures_all_in_scope_lifetimes()` encodes when opaque types implicitly capture all in-scope lifetimes, including TAITs, async opaques, RPITIT-like contexts, and Rust 2024 spans unless `use<...>` precise captures are present.
- `is_late_bound_map()` computes which function lifetime parameters are late-bound by scanning inputs, outputs, where clauses, aliases, and fully capturing opaques.

## Control Flow
The provider entry builds a `BoundVarContext` rooted either at the owner or at an enclosing trait/impl item parent, then dispatches to the appropriate HIR visit method. Item visits choose `visit_early_late` for functions and methods, `visit_early` for items whose generics are entirely early-bound, or direct traversal for items with no relevant generic parameters.

Function-like traversal records late-bound variables, visits signature types under function-elision object defaults, walks nested bodies under `Scope::Body`, and resolves parameter references through `resolve_lifetime_ref` and `resolve_type_ref`. Those lookup methods climb the current scope chain, track Debruijn depth, account for late-bound capture barriers, convert late-bound variables used from a body into `Free` references, and emit specialized APIT diagnostics when AST resolution points at an inaccessible higher-ranked binder.

Trait refs and where predicates introduce binder scopes with explicit bound variables. Nested poly trait refs use `poly_trait_ref_binder_info()` to concatenate supertrait and outer trait-ref variables where the lowering model expects one binder. Return type notation extends where-clause binder lists with the associated function's own and signature binders, while preserving the original binder list on the HIR segment for later lowering.

Opaque type visits create a `Scope::Opaque` and, when needed, first prepopulate captures for all in-scope lifetimes. Actual captures are remapped by `remap_opaque_captures()`, which creates synthetic `DefKind::LifetimeParam` definitions under the opaque using `DefPathData::OpaqueLifetime`. Capturing higher-ranked lifetimes from invalid places is accumulated and emitted once through `OpaqueCapturesHigherRankedLifetime`.

## Dependencies
- Uses HIR visitor infrastructure, HIR node shapes, `GenericParam`, `LifetimeKind`, `GenericArg`, and `Res`.
- Uses `rustc_middle::middle::resolve_bound_vars` query data including `ResolveBoundVars`, `ResolvedArg`, and `ObjectLifetimeDefault`.
- Uses `TyCtxt` queries such as `generics_of`, `hir_node_by_def_id`, `fn_sig`, `explicit_supertraits_containing_assoc_item`, `object_lifetime_default`, and `type_of`.
- Emits diagnostics from `crate::errors`, including closure HRTB inference, late-bound capture, late-bound APIT, precise capture, and opaque higher-ranked lifetime errors.
- Uses synthetic definition creation and `PerParentDisambiguatorState` to feed opaque lifetime parameters into the definitions table.

## Integration Points
- HIR type lowering consumes `named_variable_map`, `late_bound_vars_map`, `is_late_bound_map`, and `opaque_captured_lifetimes` to build typed regions, binders, and opaque generic arguments.
- `type_of.rs` and `type_of/opaque.rs` rely on correct opaque lifetime capture information before hidden type constraints are interpreted.
- `errors.rs` supplies the structured diagnostics emitted when bound-variable resolution rejects constructs.
- Trait object lowering depends on `object_lifetime_default()` and `resolve_object_lifetime_default()` to choose `'_`, named, or `'static` defaults according to context.
- Return type notation lowering depends on the extra binder bookkeeping installed by `try_append_return_type_notation_params()`.

## Risks
- Debruijn shifting is subtle around nested normal binders, concatenating trait-ref binders, and opaque capture scopes; incorrect shifts can silently bind a lifetime to the wrong binder.
- Fully capturing opaque behavior depends on edition, origin, and `use<...>` syntax. Regressions can change public lifetime capture semantics.
- Synthetic opaque lifetime creation must remain deterministic within a query and correctly disambiguated per parent.
- APIT, return type notation, supertrait HRTBs, and trait object defaulting all share the same scope stack; changes in one visitor path can affect apparently unrelated lowering cases.
- `is_late_bound_map()` uses conservative HIR and post-HIR alias inspection; incorrect alias handling can turn early-bound lifetimes into late-bound ones or vice versa.

## Test/Build Signals
- Rust compiler builds should exercise query provider wiring and ensure no duplicate `late_bound_vars` entries trigger `bug!`.
- UI tests for HRTBs, APIT, closure `for<...>` signatures, trait object lifetime defaults, RPIT/TAIT/RPITIT lifetime capture, precise captures, and return type notation are the strongest behavioral signals.
- Regression tests should include aliases in function inputs/outputs, nested associated type bindings, nested opaque types, Rust 2024 opaque capture behavior, and invalid higher-ranked lifetime capture.
- Diagnostic tests should verify `CannotCaptureLateBound`, `LateBoundInApit`, `BadPreciseCapture`, and `OpaqueCapturesHigherRankedLifetime` spans.
