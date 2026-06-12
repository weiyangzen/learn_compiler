# Research: sources/rust/compiler/rustc_hir_typeck/src/method/confirm.rs

## Purpose

`confirm.rs` implements the confirmation half of Rust method lookup. After `probe.rs` has selected a provisional `Pick`, this file commits that pick into type checking state: it records receiver adjustments, instantiates generic arguments and late-bound regions, unifies the adjusted receiver with the method receiver type, registers obligations, emits method-call lints, and returns a `MethodCallee`.

The file deliberately separates diagnostic confirmation from normal confirmation. `confirm_method_for_diagnostic` follows the same typing logic but sets `skip_record_for_diagnostics`, avoiding writes such as receiver adjustments and user type annotations while still producing a usable callee shape for diagnostics.

## Important APIs and Data Structures

- `ConfirmContext<'a, 'tcx>` is the working context for confirmation. It wraps `FnCtxt`, the method span, self expression, call expression, and the `skip_record_for_diagnostics` flag. It implements `Deref<Target = FnCtxt>` so most type-checking helpers are called directly through it.
- `ConfirmResult<'tcx>` contains the finalized `MethodCallee` plus `illegal_sized_bound: Option<Span>`, allowing the caller in `mod.rs` to convert a trait-object `Self: Sized` problem into a richer `MethodError::IllegalSizedBound`.
- `FnCtxt::confirm_method` is the normal entry point used by successful method lookup.
- `FnCtxt::confirm_method_for_diagnostic` is the side-effect-light variant for diagnostics.
- `ConfirmContext::confirm` is the main pipeline: adjust receiver, create receiver and method args, instantiate signature and predicates, detect illegal `Self: Sized` on trait objects, unify receiver, normalize signature, run legality/lint checks, register obligations, and build `MethodCallee`.
- `probe::Pick` and `probe::AutorefOrPtrAdjustment` are consumed here to materialize the selected autoderef/autoref/raw-pointer/pin receiver adjustment.

## Control Flow

The top-level flow starts in `FnCtxt::confirm_method`, which creates a `ConfirmContext` and calls `confirm`. The first committed action is `adjust_self_ty`: it reruns autoderef to the selected depth, converts autoderef steps into adjustments, applies the selected autoref, array-to-slice unsize, `*mut T` to `*const T`, or `Pin` reborrow adjustment, registers autoderef obligations, and records adjustments on `self_expr` unless this is a diagnostic-only path.

`fresh_receiver_args` then constructs the generic arguments for the receiver side of the method. Inherent impls get fresh args for the impl. Trait picks get fresh args for the trait. Where-clause picks instantiate the bound trait ref. Object picks extract the principal trait from the adjusted dynamic object type, upcast to the selected trait if needed, and instantiate bound regions.

`instantiate_method_args` checks explicit generic arguments on the path segment, lowers provided lifetime/type/const args, fills omitted method args with inference variables, combines them with parent receiver args, records a canonical user type annotation for the call expression, and normalizes the resulting `GenericArgsRef`.

`instantiate_method_sig` instantiates predicates and the function signature with all args, then replaces late-bound lifetimes with fresh inference variables. `confirm` checks for illegal trait-object `Self: Sized` predicates before registering obligations so `mod.rs` can produce a custom import/mutability diagnostic. Receiver unification is done before full signature normalization because probing may have guessed around inference variables, and trait-system queries before this point could mutate the `Self` type in ways that harm diagnostics.

After receiver unification, the file normalizes the method signature, rejects illegal explicit calls such as `Drop::drop`, emits supertrait-shadowing and ambiguous-glob-import lints, registers method predicates and well-formedness obligations if there was no illegal sized bound, and returns the callee.

## Dependencies

The implementation depends heavily on `FnCtxt` services: autoderef, adjustment construction, generic argument lowering, region and type inference variables, normalization, subtype/supertype relation checks, obligation registration, well-formedness checks, lint emission, and user type annotation recording.

Visible external rustc dependencies include:

- `rustc_hir` for expressions, path segments, mutability, generic args, and language items.
- `rustc_hir_analysis::hir_ty_lowering` for method-call generic argument lowering.
- `rustc_infer` for inference results, region origins, and opaque type behavior.
- `rustc_middle::ty` and `rustc_middle::ty::adjustment` for types, signatures, predicates, generic args, and recorded receiver adjustments.
- `rustc_trait_selection::traits` for predicate elaboration, generic predicate obligations, legality checks, and trait-object upcasting choices.
- `callee::check_legal_trait_for_method_call` for rejecting direct calls to disallowed trait methods such as `Drop::drop`.

## Integration Points

`mod.rs` calls `confirm_method` after `lookup_probe` chooses a candidate, then inspects `ConfirmResult::illegal_sized_bound` to possibly re-probe and return `MethodError::IllegalSizedBound`. Diagnostic lookup calls `confirm_method_for_diagnostic`.

`probe.rs` supplies `Pick`, `PickKind`, selected autoderef count, selected receiver adjustment, receiver type, import ids, and shadowed candidates. `confirm.rs` is responsible for turning that abstract pick into committed typeck state.

The emitted lints integrate with method-resolution compatibility policy:

- `RESOLVING_TO_ITEMS_SHADOWING_SUPERTRAIT_ITEMS` is emitted when the chosen pick shadowed supertrait candidates.
- `AMBIGUOUS_GLOB_IMPORTED_TRAITS` is emitted when the pick came from an ambiguously glob-imported trait.

The file also records user-facing type information for method turbofish arguments through `write_user_type_annotation`, which later diagnostics can use to relate HIR syntax to inferred method args.

## Risks

The confirmation pass must mirror the probe pass closely. If autoderef, receiver transformations, generic arg instantiation, or signature normalization diverge between `probe.rs` and `confirm.rs`, rustc can select a method that later fails to confirm or records incorrect adjustments.

The order of operations is important. The code explicitly avoids trait-system method calls before receiver unification, except for receiver normalization already performed during probing, because those calls can alter inferred `Self` types and degrade diagnostics.

Object picks are fragile because confirmation must recover a dynamic object principal by autodereferencing the receiver. Error regions, non-dyn-compatible traits, and unusual arbitrary self types are handled with error args or delayed bugs, but mismatches here can produce confusing internal diagnostics.

The illegal `Self: Sized` path intentionally skips normal obligation registration so a custom diagnostic can be emitted. Changes to when predicates are elaborated or registered could duplicate errors or suppress the tailored hint path in `mod.rs`.

Pin and arbitrary self type support add special receiver transformations. Incorrect `ReborrowPin` handling or receiver-step accounting would affect both type correctness and compatibility lints.

## Test and Build Signals

The file references behavior covered by rustc UI tests, including `tests/ui/issues/issue-35976.rs` for illegal sized bounds on trait objects. It also contains comments tied to issue `#28609` for function type well-formedness with inherent impls and late-bound regions.

Useful validation signals for changes here would include method-call UI tests covering autoderef/autoref, array unsizing, raw pointer receiver conversion, pinned receiver reborrowing, trait object method calls, explicit `drop`, supertrait item shadowing, ambiguous glob-imported traits, method turbofish args, and diagnostics-only lookup paths.

Build failures are likely to appear in `rustc_hir_typeck` and trait-selection APIs because this file uses many internal rustc type APIs with strict lifetime and inference-state contracts.
