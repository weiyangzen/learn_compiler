# Research: sources/llvm-project/mlir/include/mlir/Dialect/Vector/Transforms/VectorTransforms.h

## Purpose
This header exposes higher-level Vector dialect transformation options and standalone helper transformations. It wraps rewrite-pattern configuration in `VectorTransformsOptions` and declares direct transformations for transfer splitting, transfer flow optimization, contraction shape cleanup, and redundant mask elimination.

## Important APIs/Data Structures
`VectorTransformsOptions` stores four enum controls: `VectorContractLowering`, `VectorMultiReductionLowering`, `VectorTransposeLowering`, and `VectorTransferSplit`. Setter methods mutate the option struct and return `*this` for fluent configuration. `VscaleRange` records minimum and maximum `vector.vscale` values. Important functions include `splitFullAndPartialTransfer`, `transferOpflowOpt`, `castAwayContractionLeadingOneDim`, and `eliminateVectorMasks`.

## Control Flow
Clients construct options, call the direct transformation on an operation or function, and inspect `LogicalResult` or returned values. `splitFullAndPartialTransfer` can optionally return the created `scf::IfOp` through an out parameter. `eliminateVectorMasks` only acts when a `VscaleRange` is provided, otherwise it is specified to do nothing.

## Dependencies
The header depends on `VectorRewritePatterns.h`, vector utilities, and function interfaces. It forward declares `MLIRContext`, `VectorTransferOpInterface`, `RewritePatternSet`, `RewriterBase`, and `scf::IfOp`. The enum types are generated through the rewrite-pattern include chain.

## Integration Points
This file is used by passes that need direct Vector transformations rather than only pattern population. It connects transfer splitting to SCF control flow, contraction simplification to mask-aware rewrites, and mask elimination to function-level IR rewriting.

## Risks
Transfer splitting has strict preconditions around minor identity permutation maps and matching memref/vector rank. `castAwayContractionLeadingOneDim` must preserve mask behavior. Mask elimination depends on correct vscale range reasoning and can be unsafe if dynamic shape assumptions are wrong.

## Test/Build Signals
Build requires generated vector transform enum headers and implementations for the declared helpers. Tests should check transfer read fast/slow path splitting, transfer flow forwarding and dead write removal, contraction leading-one-dim removal with masks, and vscale-dependent mask folding behavior.
