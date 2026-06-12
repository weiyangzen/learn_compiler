# Research: sources/llvm-project/mlir/lib/Dialect/SCF/Transforms/ForToWhile.cpp

## Purpose

`ForToWhile.cpp` implements the `scf-for-to-while` pass. It rewrites `scf.for` loops into equivalent `scf.while` loops by making the induction variable an explicit loop-carried value and moving the original for body into the while `after` region.

## Important APIs/data structures

- `ForLoopLoweringPattern` is an `OpRewritePattern<scf::ForOp>` that performs the conversion.
- `ForToWhileLoop` is the generated pass wrapper based on `SCFForToWhileLoopBase`.
- `createForToWhileLoopPass()` returns the pass instance.
- Key operations created or modified:
  - `scf::WhileOp`
  - `arith::CmpIOp`
  - `arith::AddIOp`
  - `scf::ConditionOp`
  - existing `scf::YieldOp` terminators

## Control Flow

The rewrite constructs the while loop-carried type list by placing the original for induction-variable type first, followed by all `iter_args` types. Initial operands are the for lower bound followed by the for init args.

The new while `before` region receives the explicit induction variable and loop-carried values as block arguments. It compares the carried induction variable against the original upper bound using unsigned-less-than or signed-less-than according to the for op's `unsigned` attribute. It then creates `scf.condition`, forwarding all before-region block arguments to the `after` region when the condition is true.

The new while `after` region has the same block argument list. The pattern inserts `iv + step`, replaces uses of the old for body block arguments with after-region arguments, moves all original for body operations into the after block, and prepends the incremented induction variable to each moved `scf.yield`.

The original `scf.for` results are replaced by while results starting at index one, because while result zero is the final carried induction variable. The original for op is then erased.

The pass driver installs this rewrite pattern and applies it greedily to the current operation.

## Dependencies

- `mlir/Dialect/SCF/Transforms/Passes.h` and generated pass declarations.
- Arith dialect for comparison and induction-variable increment.
- SCF dialect for `ForOp`, `WhileOp`, `ConditionOp`, and `YieldOp`.
- Pattern rewriting and greedy pattern driver.

## Integration Points

- The pass factory is part of the SCF transforms library and can be registered with MLIR pass pipelines.
- The conversion produces canonical `scf.while` shape expected by `SCF.cpp` verifier/canonicalizers: `before` terminates with `scf.condition`, `after` terminates with `scf.yield`.
- It preserves original for attributes by passing `forOp->getAttrs()` into the created while op.

## Risks

- The while op returns one extra value for the carried induction variable. The rewrite must offset all original for result replacements by one.
- Moving original body operations after creating the increment requires the yield operands to be updated with the new induction variable. Missing this would make the while loop non-progressing.
- The comparison predicate uses signed or unsigned less-than based on the for op. Incorrect predicate selection changes loop trip count for integer bounds.
- The pattern assumes normal `scf.for` region structure with a yield terminator and aligned body arguments.

## Test/build signals

- Build depends on generated `GEN_PASS_DEF_SCFFORTOWHILELOOP` declarations and links through `MLIRSCFTransforms`.
- Pass tests should check loops with and without iter args, signed and unsigned comparisons, integer and index induction variables, and yielded loop-carried results.
- Result replacement tests should verify that users of original for results receive while results excluding the extra induction-variable result.
- Verifier tests on the output should confirm valid `scf.while` before/after terminators and matching argument/result types.
