# Research: sources/rust/compiler/rustc_type_ir/src/ty_kind/closure.rs

## Purpose

`closure.rs` defines the generic argument layout and accessors for closures, coroutine-closures, and coroutines in `rustc_type_ir`. It documents why closure/coroutine types carry parent generic arguments plus synthetic type arguments for kind, signature, resume/yield/return types, and captured upvars.

## Important APIs and Data Structures

- `ClosureArgs<I>` wraps generic args for normal closures; `ClosureArgsParts<I>` names parent args, closure kind type, closure signature-as-fn-pointer type, and tupled upvars.
- `CoroutineClosureArgs<I>` and `CoroutineClosureArgsParts<I>` add coroutine-closure signature parts and a by-reference capture signature used for self-borrowing async closures.
- `CoroutineClosureSignature<I>` extracts tupled inputs, resume, yield, return, and `FnSigKind` from the signature-parts function pointer.
- `CoroutineArgs<I>` and `CoroutineArgsParts<I>` represent regular coroutine parent args, coroutine kind, resume/yield/return types, and tupled upvars.
- `GenSig<I>` is the resume/yield/return signature view for coroutines.
- Internal visitors/folders `HasRegionsBoundAt` and `FoldEscapingRegions` detect self-borrows and instantiate escaping bound regions with an environment region.

## Control Flow

Each `new` constructor concatenates `parent_args` with synthetic arguments in a fixed order. Each `split` delegates to interner-provided `split_*_args` methods, and the public accessors assume the same ordering. Closure and coroutine `upvar_tys` return an empty list for error types, panic if called while tupled upvars are still inference variables, and otherwise unpack tuple fields. Normal closure signatures are recovered by expecting the signature type to be `TyKind::FnPtr`. Coroutine-closure signatures unpack a function pointer shaped like `fn(resume_ty, tupled_inputs_ty) -> (yield_ty, return_ty)`.

For async/coroutine closures, `to_coroutine_given_kind_and_upvars` computes the output coroutine's tupled upvars from the requested closure kind. `Fn` and `FnMut` instantiate a `for<'env>` capture-by-reference function signature with the call environment region, then combine tupled inputs and borrowed captures. `FnOnce` combines tupled inputs and by-move closure upvars. Binder depth is tracked manually while folding/visiting nested binders.

## Dependencies

The file depends on `Interner`, `Ty`, `FnSigKind`, `ClosureKind`, `Binder`, `DebruijnIndex`, type folding/visiting traits, `DelayedMap`, `shift_region`, and derive macros for fold/visit/lift behavior. It assumes interner methods can split closure, coroutine-closure, and coroutine argument lists.

## Integration Points

`TyKind::Closure`, `TyKind::CoroutineClosure`, and `TyKind::Coroutine` store raw `GenericArgs`; this file is the typed interface for interpreting them. HIR type checking creates these argument lists with inference variables, upvar analysis later fills tupled captures, borrow checking uses self-borrow information, and codegen needs parent args and coroutine kind to select the right body. The APIs also integrate with visitor/folder logic for detecting escaping bound regions.

## Risks

The argument ordering is an implicit ABI inside the compiler; constructor and splitter mismatches would corrupt closure/coroutine interpretation. Calling `upvar_tys` before capture inference panics. `FoldEscapingRegions` asserts that no region escapes beyond the binder being instantiated. Incorrect by-ref capture construction would make async closure borrowing unsound or reject valid programs. Error paths intentionally return conservative values, so diagnostics may hide follow-on failures.

## Test and Build Signals

Signals include compiler UI tests for closures, async closures, coroutines, upvar capture modes, `Fn`/`FnMut`/`FnOnce` selection, self-borrowing async closure borrowck, and higher-ranked closure signatures. Build coverage should include the generic derive macros and both stable and nightly feature combinations.
