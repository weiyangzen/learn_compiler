# Research: sources/rust/compiler/rustc_public_bridge/src/builder.rs

## Purpose

`builder.rs` builds a monomorphic rustc MIR body for a selected `ty::Instance`, including constant evaluation within the body.

## Important APIs and Data Structures

- `BodyBuilder<'tcx>` stores `TyCtxt<'tcx>` and `ty::Instance<'tcx>`.
- `BodyBuilder::new` normalizes intrinsic instances to raw item instances so fallback bodies can be retrieved.
- `BodyBuilder::build` returns a `mir::Body<'tcx>`.
- The `MutVisitor` impl evaluates `mir::ConstOperand` values and replaces them with `mir::Const::Val`.

## Control Flow

Construction may rewrite intrinsic instances. `build` clones the instance MIR, then either instantiates/normalizes it under `TypingEnv::fully_monomorphized()` and visits constants, or returns the body unchanged for already monomorphic anonymous constants. Constant operand visitation evaluates each constant; reported errors are left unchanged, while `TooGeneric` is considered unreachable for a monomorphic instance.

## Dependencies

The file depends on `rustc_hir::def::DefKind`, `rustc_middle::mir`, `rustc_middle::mir::visit::MutVisitor`, and rustc type context/instance APIs.

## Integration Points

Bridge context methods use this builder when exposing monomorphic MIR bodies for instances. Stable MIR conversion can then translate the resulting rustc body into public MIR.

## Risks

The builder assumes monomorphization has enough information to evaluate constants. `TooGeneric` panics, and reported const-eval errors leave constants unevaluated. Intrinsic handling depends on rustc fallback-body behavior.

## Test and Build Signals

Signals include building monomorphic bodies for generic functions, intrinsics with fallback bodies, anonymous constants, constants that evaluate successfully, reported const-eval failures, and cases that should never remain too generic.
