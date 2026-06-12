# Research: sources/rust/compiler/rustc_hir_typeck/src/check.rs

## Purpose

This file contains the core helper for type-checking function and closure bodies. It sets up return coercion, checks parameters, records liberated signatures, checks the body tail, relates actual and declared return types, and validates special lang item function signatures.

## Important APIs and Data Structures

- `check_fn` is the main function/closure body checker and returns updated coroutine type information.
- `FnCtxt` fields used here include `coroutine_types`, `ret_coercion`, `is_whole_body`, `typeck_results`, and divergence tracking.
- `CoerceMany` aggregates explicit `return` expressions and body tail expressions into the declared return type.
- `GatherLocalsVisitor` gathers parameter bindings before pattern checking.
- `check_panic_info_fn` validates `#[panic_handler]` functions as `fn(&PanicInfo) -> !`.
- `check_lang_start_fn` validates the `start` lang item signature.

## Control Flow

`check_fn` replaces opaque return types with inference variables, initializes return coercion, gathers parameter locals, and synthesizes the hidden `VaList` input for C-variadic functions. It then checks each parameter pattern against the function signature input type, adds child-function well-formedness obligations where needed, enforces sized parameters unless unsized params are allowed, and records each parameter type.

After recording the liberated function signature, it enforces child return sizedness, checks the body tail through `check_return_or_body_tail`, completes return coercion, and demands the actual return type be a subtype/supertype-compatible result of the opaque-replaced return type. Finally it validates special lang item signatures for panic handler and start functions and returns any coroutine type state.

## Dependencies

The file depends on HIR function declarations and bodies, lang items, rustc inference region variables, well-formedness obligations, `TyCtxt`, binders, local coercion and local gathering modules, `check_function_signature` from `rustc_hir_analysis`, and trait obligation cause codes.

## Integration Points

The surrounding type-checking driver calls `check_fn` for fn items, closures, coroutine bodies, and typeck children. Its parameter and return results populate `typeck_results`, feed later writeback, and create obligations for trait selection. Lang item checks integrate with compiler runtime entry points.

## Risks

Opaque return replacement is deliberately used before return coercion to avoid recursive opaque fallback issues; changing that can affect RPIT inference. C-variadic `VaList` injection must stay aligned with body parameters. Sized checks differ between root and typeck-child contexts. The panic and start lang item signature construction uses bound regions and generic parameters, so off-by-one bound variable mistakes would produce false diagnostics.

## Test/Build Signals

Signals include UI tests for function return coercions, parameter pattern checking, never-pattern divergence, unsized argument and return diagnostics, C-variadic functions, coroutine/closure body checking, panic handler signatures, and `start` lang item signatures. Successful builds also indicate typeck result insertion and well-formedness obligation construction remain valid.
