# Research: sources/rust/compiler/rustc_hir_typeck/src/lib.rs

## Purpose

`lib.rs` is the crate root and main query driver for HIR type checking. It declares the typeck submodules, constructs the root type-checking context for a body owner, orchestrates function/constant/body checking, runs post-body validation, resolves inference variables, and installs query providers.

## Important APIs and Data Structures

- Query entry points: `typeck_root()`, `inspect_typeck()`, `typeck_with_inspect()`, `used_trait_imports()`, and `provide()`.
- Error helper macro: `type_error_struct!`, which downgrades diagnostics involving error types.
- Context and checking dependencies: `TypeckRootCtxt`, `FnCtxt`, `check_fn()`, `GatherLocalsVisitor`, coercion, expectation, divergence, fallback, closure analysis, opaque type handling, writeback, loop checking, and inline asm checking.
- Utility functions: `extend_err_with_const_context()`, `infer_type_if_missing()`, `report_unexpected_variant_res()`, and `fatally_break_rust()`.
- Shared data structures: `CoroutineTypes`, `Needs`, `PlaceOp`, `BreakableCtxt`, `EnclosingBreakables`, and `TupleArgumentsFlag`.

## Control Flow

`typeck_with_inspect()` asserts the requested owner is a typeck root, finds its HIR node and body, creates `TypeckRootCtxt`, optionally attaches an obligation inspector, and constructs `FnCtxt`. Global assembly fake bodies are checked as expressions. Function-like nodes lower or fetch the signature, validate ABI, run loop checks, liberate and normalize input/output types, optionally check naked functions, and then call `check_fn()`. Non-function bodies infer or fetch the expected type, run loop checks, normalize and register well-formedness obligations, enforce sizedness for anonymous constants, and check the body expression coercible to the expected type.

After the primary body check, the driver checks repeat expressions, handles opaque uses where needed, performs inference fallback, checks casts, selects obligations, analyzes closures/coroutines, drains deferred sized obligations, handles opaque types again, drains stalled coroutine obligations, reports ambiguity errors when not tainted, checks inline assembly, resolves type variables into `TypeckResults`, and verifies the owner id. `provide()` installs query providers for method autoderef steps, typeck, used trait imports, and transmute checking.

## Dependencies

The crate root depends on most rustc middle and HIR APIs: `TyCtxt`, query providers, HIR nodes and signatures, type lowering, trait obligation machinery, codegen attributes, ABI checks, spans, diagnostics, and many crate-local submodules. It also depends on feature-gated compiler internals such as `never_type`, `iter_intersperse`, and deref patterns.

## Integration Points

This file is the integration hub for `rustc_hir_typeck`. It connects the query system to body type checking, delegates loop validation to `loops`, local binding setup to `gather_locals`, intrinsic transmute checking to `intrinsicck`, inline asm validation to `inline_asm`, function body checking to `check`, and later result writing to `writeback`. `inspect_typeck()` is a special external-tool hook for inspecting root obligations under the new trait solver.

## Risks

Ordering is critical. Opaque type handling must occur before ambiguity reporting because defining uses may resolve inference. Repeat expressions are checked before fallback to avoid confusing array length and `Copy` errors. Casts intentionally run after fallback for compatibility. `fcx.check_asms()` must run after type information is sufficiently resolved. The code also distinguishes typeck roots from child closures because closures share the outer inference environment.

## Test and Build Signals

Signals include successful query compilation and broad rustc UI coverage for functions, closures, constants/statics, anonymous constants, ABI errors, naked functions, loops, repeat expressions, casts, opaque return types, coroutine obligations, ambiguity errors, inline asm, and transmute checks. External-tool behavior around `inspect_typeck()` and obligation inspection is another integration signal.
