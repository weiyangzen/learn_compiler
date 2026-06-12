# Research: sources/rust/compiler/rustc_middle/src/ty/abstract_const.rs

## Purpose

`ty/abstract_const.rs` defines the small abstract-constant interface used for generic const evaluability. It represents const-expression casts and provides a `TyCtxt` helper for expanding unevaluated abstract constants.

## Important APIs/Data Structures

`CastKind` distinguishes `As` casts from `Use` value-forcing casts in abstract consts. `NotConstEvaluatable` records an emitted error, inference mention, or parameter mention. `BoundAbstractConst<'tcx>` is the query result type for optional abstract const bodies bound over generic arguments. `TyCtxt::expand_abstract_consts` folds a type-foldable value and replaces abstract unevaluated constants when available.

## Control Flow

`expand_abstract_consts` defines a local `Expander` folder. `fold_ty` skips traversal unless the type has const-projection flags. `fold_const` detects `ConstKind::Unevaluated`, queries `tcx.thir_abstract_const`, converts query errors to error constants, instantiates found abstract consts with erased/anonymized unevaluated args, and recursively folds the replacement. Non-abstract constants use normal super-folding.

## Dependencies

The file depends on type folding/visiting traits, `TyCtxt`, `Ty`, `Const`, `EarlyBinder`, abstract const query plumbing, and `ErrorGuaranteed`.

## Integration Points

Const-evaluability checking and trait obligations use this abstraction to reason about generic const expressions before full evaluation. Selection errors can carry `NotConstEvaluatable`, and const-expression nodes in `ty/consts/kind.rs` refer to `CastKind`.

## Risks

Incorrect expansion can erase needed unevaluated structure or fail to substitute generic args consistently. Skipping type folding based on flags is a performance optimization that depends on accurate type flags. Error constants must not hide already-reported diagnostics.

## Test/Build Signals

Build signals include successful abstract-const query use and folding implementations. Test signals should cover generic const expressions, unevaluated constants with arguments, casts and use nodes, inference/parameter rejection, query errors, and const-projection folding under nested types.
