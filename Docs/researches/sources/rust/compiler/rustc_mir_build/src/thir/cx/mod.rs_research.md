# Research: sources/rust/compiler/rustc_mir_build/src/thir/cx/mod.rs

## Purpose
This file defines the context and query implementation for converting one typed HIR body into THIR. It owns `ThirBuildCx`, initializes body-level state from `TyCtxt` and `TypeckResults`, lowers parameters before the body expression, and exposes `thir_body` as the implementation of the `TyCtxt::thir_body` query.

## Important APIs and Data Structures
`thir_body(tcx, owner_def)` returns `Result<(&Steal<Thir<'tcx>>, ExprId), ErrorGuaranteed>`. It builds a `ThirBuildCx`, populates `thir.params`, lowers the body expression, and allocates the finished THIR in the query arena.

`ThirBuildCx` stores the compiler context, the mutable `Thir`, a `TypingEnv`, a shared `TypeckResults`, an `apply_adjustments` flag, and the body owner `DefId`.

`ThirBuildCx::new` computes the `BodyTy` for functions, closures, consts, statics, and global asm, creates an empty `Thir`, fetches typeck results, and disables adjustment lowering for bodies marked with `#[custom_mir]`.

`pattern_from_hir` and `pattern_from_hir_with_annotation` delegate HIR-to-THIR pattern lowering to `crate::thir::pattern::pat_from_hir`.

`closure_env_param` synthesizes the implicit closure/coroutine environment parameter. `explicit_params` lowers user-visible function parameters, including C variadic `VaList`, implicit self metadata, type spans, and parameter patterns.

## Control Flow
`thir_body` first rejects invalid type-const queries via a debug assertion, fetches the HIR body, creates a build context, and short-circuits if type checking was tainted by errors.

If the owner has a function declaration, it constructs parameters in source-oriented order: optional closure environment first, then explicit parameters. For coroutines with no HIR params, it inserts a unit resume argument.

After parameters are lowered, `thir_body` lowers the body value with `cx.mirror_expr`, then returns the allocated `Steal<Thir>` and root expression id.

`explicit_params` maps each HIR parameter to a `Param`, choosing its type from the liberated function signature except for the synthesized C variadic `VaList` input. It lowers the pattern through pattern lowering so match/refutability checks can later inspect parameter patterns.

## Dependencies
This file depends on `rustc_hir` body ownership and declarations, `rustc_middle::thir` definitions, `rustc_middle::ty` type context and typeck outputs, lang items such as `VaList`, and the `Steal` container used by query results.

Sibling modules `block` and `expr` extend `ThirBuildCx` with lowering functionality. The pattern module is called for parameter and let/match pattern lowering.

## Integration Points
`thir_body` is a query implementation used by downstream MIR construction, match checking, and debug printing. The returned `Steal<Thir>` indicates that later consumers may take ownership of THIR once.

The `typing_env` created here is passed to pattern lowering and expression lowering. The file notes a FIXME that body analysis should reveal opaques defined by the body, making this a future integration point with opaque type handling.

Parameter lowering feeds directly into match checking, which later checks function and closure arguments for irrefutability.

## Risks
The main risk is incorrect body-level type selection. `BodyTy::Const` intentionally uses the declared const/static type, not the adjusted body type, because NLL equates it with the return place.

The `apply_adjustments` flag is special-cased for `custom_mir`; if that attribute handling changes, THIR for custom MIR can become over-lowered.

Closure and coroutine environment parameter synthesis assumes the closure type matches one of the expected `ty::Closure`, `ty::Coroutine`, or `ty::CoroutineClosure` forms.

## Test and Build Signals
Useful tests include THIR and MIR tests for functions, closures, coroutines, const/static bodies, global asm, C variadic functions, custom MIR, and parameter pattern diagnostics.

Compiler build signals include breakage when `BodyOwnerKind`, closure type kinds, `Param`, or `BodyTy` change. Query-cycle or stolen-THIR failures would indicate integration issues with downstream consumers.
