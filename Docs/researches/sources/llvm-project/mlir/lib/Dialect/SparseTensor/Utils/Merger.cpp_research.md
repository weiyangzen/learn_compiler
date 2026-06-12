# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Utils/Merger.cpp

## Purpose

This file implements the sparse tensor merger: an expression tree and iteration-lattice engine used by sparse tensor code generation. It recognizes tensor expressions from `linalg.generic`, classifies operations by sparsity behavior, constructs lattice sets for coiteration, simplifies lattice conditions, and rebuilds MLIR operations from expression nodes.

## Important APIs/data structures

- `TensorExp` stores expression nodes with `Kind`, child expression ids, tensor or loop ids, invariant values, source operations, and attributes.
- `Merger` owns expression nodes, lattice points, lattice sets, tensor/loop level mappings, sparse level types, unresolved levels, dependent-loop metadata, and loop bounds.
- Lattice APIs include `addTensorExp`, `addLoopVarExp`, `addInvariantExp`, `addSynZeroExp`, `addExp`, `addLat`, `addSet`, `conjLat`, `conjSet`, `disjSet`, `disjSetWithZero`, `combiSet`, `mapSet`, `mapBinWithSynZeroSet`, and `optimizeSet`.
- Analysis helpers include `simplifyCond`, `latGT`, `onlyDenseDiff`, `expContainsTensor`, `hasNegateOnOut`, `isSingleCondition`, `hasAnySparse`, `hasSparseIdxReduction`, `maybeZero`, and `inferType`.
- Build APIs include `buildLattices`, `buildTensorExpFromLinalg`, `buildTensorExp`, and `buildExp`.

## Control Flow

Construction initializes tensor counts, the output tensor id, the synthetic tensor id, loop count, sparse-output flag, level type tables, tensor-loop mappings, dependent-loop data, and loop bounds.

Expression construction walks `linalg.generic` semantics backward from the yield value. Block arguments become tensor, scalar, or invariant expressions; in-region operations become recognized unary, binary, ternary, or dense-only expression nodes. Unsupported expressions return no expression unless all operands have only dense dependencies, in which case they may be represented as `kDenseOp`.

Lattice construction recurses over expression nodes for a given loop. Leaf expressions create a single lattice point. Zero-preserving unary operations map over child sets. Multiplicative and division-by-nonzero forms use conjunction. Additive, subtraction, bitwise-or/xor, and comparisons use disjunction, with special synthetic-zero handling for comparisons. Custom sparse unary/binary/reduce/select operations use their regions and identities to determine which lattice regions are included.

Expression rebuilding maps `TensorExp::Kind` back to MLIR operations. Built-in arithmetic, math, and complex operations are recreated directly; custom sparse regions are cloned through `insertYieldOp`; dense fallback operations are cloned with operand remapping.

## Dependencies

The file includes `Merger.h`, arith, complex, math, and sparse tensor IR headers, `mlir/IR/Operation.h`, LLVM debug support, and `<optional>`. It uses linalg generic/yield operations, sparse tensor custom operations, arith constants and comparisons, complex constants and operations, math operations, MLIR rewriting, attributes, regions, blocks, and LLVM bit vectors/debug output.

## Integration Points

The merger integrates with sparse tensor sparsification: it consumes `linalg::GenericOp`, produces expression ids and lattice sets, and later rebuilds operations during code generation. It depends on tensor-loop and level-type metadata supplied through the `Merger` object. Debug-only `dumpExp`, `dumpLat`, `dumpSet`, and `dumpBits` provide inspection of expression and lattice state.

## Risks

The admissibility logic intentionally rejects or narrows several operations. Division is accepted only when the right-hand side is known nonzero; shifts require invariant shift amounts. Some comparison rejection checks use conjunctions over mutually exclusive predicates, which makes the guard difficult to satisfy and deserves scrutiny if comparison sparsification changes. Custom operation regions are cloned into the rewrite stream, so operand and region shape assumptions must stay aligned with sparse tensor op definitions. Many invalid states are handled with `assert` or `llvm_unreachable`, making correctness dependent on earlier validation.

## Test/build signals

`MLIRSparseTensorUtils` builds this file and links arith, complex, IR, linalg, and sparse tensor enum libraries. Useful test signals include successful sparsification of linalg generic expressions containing arithmetic, complex/math unary ops, sparse custom unary/binary/reduce/select ops, dense fallback operations, sparse outputs, and comparisons with synthetic zero. Debug builds can validate lattice invariants through assertions and dump methods.
