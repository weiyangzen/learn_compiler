# Research: sources/rust/compiler/rustc_traits/src/codegen.rs

## Purpose
This file resolves monomorphic trait obligations during code generation to the `ImplSource` that should be emitted or called. It assumes regions can be ignored and inputs are normalized.

## Important APIs/Data Structures
The main provider is `codegen_select_candidate`, returning `Result<&ImplSource<'tcx, ()>, CodegenObligationError>`. It uses `PseudoCanonicalInput<TraitRef>`, `SelectionContext`, `ObligationCtxt`, and `ScrubbedTraitError`.

## Control Flow
The query creates a region-ignoring inference context, selects the root obligation, registers nested obligations from the selected impl source, and evaluates fulfillment. Cycle errors are reported immediately because monomorphization expects type checking to have already succeeded. The final impl source is resolved, regions are erased, and unconstrained inference variables produce `UnconstrainedParam`.

## Dependencies
The file depends on `rustc_infer` for inference context construction, `rustc_trait_selection` for selection and fulfillment, and `rustc_middle` for `ImplSource`, `TyCtxt`, and codegen error types.

## Integration Points
`rustc_traits::provide` assigns this function to `p.codegen_select_candidate`. Monomorphization and backend codegen use the result to decide which impl, builtin implementation, closure, coroutine, or other source backs a trait call.

## Risks
This provider is shallow initially but uses fulfillment to resolve nested inference affecting impl parameters. If unresolved non-region inference leaks into the query result, stable hashing can ICE, so the code explicitly rejects it. Ambiguity and unimplemented obligations at codegen time indicate earlier type checking gaps.

## Test/Build Signals
Signals include codegen tests for trait dispatch, cycle-overflow diagnostics after monomorphization, and checks that unconstrained impl parameters do not ICE stable hashing. Successful `rustc_traits` build validates provider type signatures.
