# Research: sources/llvm-project/mlir/include/mlir/Dialect/SCF/Transforms/Passes.td

## Purpose
Declares SCF transformation passes, pass names, options, constructors, and dependent dialects.

## Important APIs/Data Structures
Defines passes for for-loop canonicalization, peeling, specialization, parallel fusion, test parallel collapsing, parallel specialization, parallel tiling, range folding, forall-to-for, forall-to-parallel, parallel-for-to-nested-fors, and for-to-while conversion. Options include peel-front, skip-partial, collapsed indices, tile sizes, and no-min-max-bounds.

## Control Flow
Pass descriptions specify transformations: canonicalize affine min/max in loops, peel partial iterations, fuse adjacent parallel loops, collapse loops for testing, tile parallel loops, rewrite forall/parallel forms, and convert `scf.for` to `scf.while` with condition in the before region.

## Dependencies
Depends on MLIR pass TableGen definitions and lists dialect dependencies such as affine, tensor, memref, and arithmetic where transformations introduce or inspect those ops.

## Integration Points
Feeds generated pass factories/docs used by `Passes.h` and pass implementation files.

## Risks
Some transformations rely on static or analyzable loop structure. Test-only passes should remain isolated. Dependent dialect lists must cover all ops created during rewrites.

## Test/Build Signals
Generated pass declarations/docs plus pipeline invocation by command-line names. Tests should cover options, invalid loop forms, dynamic bounds, conversion correctness, and dependent dialect loading.
