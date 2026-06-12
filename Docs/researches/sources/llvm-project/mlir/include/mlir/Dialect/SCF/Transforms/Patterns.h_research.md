# Research: sources/llvm-project/mlir/include/mlir/Dialect/SCF/Transforms/Patterns.h

## Purpose
Declares reusable SCF rewrite pattern population APIs.

## Important APIs/Data Structures
Defines `ForLoopPipeliningPattern`, an `OpRewritePattern<ForOp>` wrapper around `pipelineForLoop`. Declares population helpers for structural type conversions and legality, loop pipelining, for-loop canonicalization, uplifting while-to-for, and rotating while loops.

## Control Flow
Pattern population functions add rewrite patterns to a `RewritePatternSet` and, for structural conversion, may configure `ConversionTarget` legality. The pipelining pattern rewrites one `scf.for` according to `PipeliningOption`.

## Dependencies
Depends on `SCF.h`, `Transforms.h`, and MLIR pattern matching APIs; forward declares conversion infrastructure.

## Integration Points
Used by passes and transform ops that want SCF rewrites without owning full pass logic.

## Risks
Structural conversion legality must match the provided `TypeConverter`; otherwise conversion may leave illegal SCF ops. Pipelining can fail if schedule/predication options are inconsistent with loop contents.

## Test/Build Signals
Compilation validates declarations. Pattern tests should call population APIs in isolation and verify rewrites for structural type changes, affine min/max canonicalization, while rotation/uplift, and pipelined loops.
