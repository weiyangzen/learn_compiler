# Research: sources/rust/compiler/rustc_hir_analysis/src/hir_ty_lowering/generics.rs

## Purpose

`generics.rs` checks and lowers HIR generic arguments for paths into `ty::GenericArgsRef`. It enforces the expected lifetime/type/const argument counts, reports argument-kind mismatches, handles elided or inferred arguments, rejects explicit late-bound lifetime arguments, and delegates wrong-count diagnostics to `WrongNumberOfGenericArgs`.

## Important APIs and Data Structures

- `lower_generic_args` is the main lowering routine. It walks parent generics from outermost to innermost, combines `parent_args`, explicit HIR arguments, inferred arguments, and optional `Self` into a complete `GenericArgsRef`.
- `check_generic_arg_count_for_value_path` wraps `check_generic_arg_count` for function/value paths and records whether the syntax is a method call.
- `check_generic_arg_count` validates lifetime and type/const counts for a path segment, accounts for defaults, `Self`, synthetic `impl Trait` parameters, and `infer_args`, and returns `GenericArgCountResult`.
- `prohibit_explicit_late_bound_lifetimes` emits E0794 or the `LATE_BOUND_LIFETIME_ARGUMENTS` lint when explicit lifetime arguments are supplied where late-bound lifetime parameters exist.
- `generic_arg_mismatch_err` emits E0747 when an argument kind does not match the expected generic parameter kind and can suggest braces for const generics or reordering arguments.
- The file depends on `GenericArgsLowerer` for context-specific lowering of provided and inferred generic kinds.

## Control Flow

`check_generic_arg_count` first derives parameter counts, default counts, named type/const counts, synthetic type parameter counts, and whether lifetimes can be inferred. Associated item constraints outside type positions are prohibited. It then checks lifetime count ranges, emits late-bound lifetime diagnostics if needed, and checks type/const counts against minimum and maximum accepted values. Count failures construct `GenericArgsInfo` and emit `WrongNumberOfGenericArgs`, while recording invalid argument indexes for later suppression.

`lower_generic_args` builds a stack of the target item and all generic parents, then pops from outermost to innermost. For each segment it reuses already-supplied parent arguments, injects `Self` if required, asks the `GenericArgsLowerer` for segment HIR arguments and inference policy, and then matches user arguments against remaining parameters. Correct kind matches are lowered via `provided_kind`; missing parameters are filled by `inferred_kind`; type/const arguments encountered before lifetime parameters force lifetime inference; true kind mismatches emit E0747 and suppress cascading argument use.

When an argument remains after all parameters are consumed, the code distinguishes already-reported count errors, explicit late-bound lifetimes, and misordered lifetimes that appeared after inferred lifetime parameters. Remaining parameters after arguments are exhausted are inferred.

## Dependencies

The file depends on `rustc_hir` generic arguments and path segments, `rustc_middle::ty` generic parameter definitions and argument lists, `rustc_errors` diagnostics and applicability, `rustc_session` late-bound lifetime lint, `rustc_ast::ParamKindOrd` for ordering notes, `rustc_trait_selection::traits` for supertrait checks in an impl-header diagnostic case, and sibling lowering types such as `HirTyLowerer`, `GenericArgsLowerer`, `GenericArgCountResult`, `ExplicitLateBound`, `GenericArgPosition`, and `IsMethodCall`.

## Integration Points

Path, type, value, associated item, and trait reference lowering call these routines before constructing `ty` paths. Count diagnostics integrate with `errors/wrong_number_of_generic_args.rs`; associated item constraint prohibition integrates with `hir_ty_lowering/errors.rs`; downstream lowering receives invalid argument indexes through `GenericArgCountMismatch` to avoid duplicate diagnostics. The output `GenericArgsRef` feeds trait refs, ADTs, associated aliases, functions, and return type notation.

## Risks

Generic argument order is subtle because lifetimes may be elided, type and const parameters can have defaults, `Self` may be implicit, synthetic `impl Trait` parameters must not be user-addressable, and late-bound lifetime arguments are sometimes linted rather than hard errors. Incorrect inference or suppression can create cascaded diagnostics or wrong substitutions. Parent-generic stacking must preserve exact `param.index` ordering across nested items and associated items.

## Test and Build Signals

Relevant tests cover E0747 kind mismatches, E0794 late-bound lifetime arguments, E0107 wrong counts, defaulted generic parameters, const generic brace suggestions, array-length const suggestions, misordered lifetime/type/const arguments, method-call turbofish inference, synthetic `impl Trait` arguments, and impl-header associated type constraint mistakes. Build signals include successful `rustc_hir_analysis` compilation and stable UI output for generic argument diagnostics.
