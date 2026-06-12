# Research: sources/llvm-project/polly/include/polly/MatmulOptimizer.h

## Purpose

`MatmulOptimizer.h` declares a BLIS-style matrix multiplication schedule transformation. It recognizes a matrix multiplication schedule band and rewrites loop structure toward macro-kernel and micro-kernel forms.

## Important APIs and Data Structures

- `isl::schedule_node tryOptimizeMatMulPattern(isl::schedule_node Node, const llvm::TargetTransformInfo *TTI, const Dependences *D)` is the entry point.
- The input node must contain a band that passes the matrix-multiplication pattern check in the implementation.
- `TargetTransformInfo` provides target-specific parameters, while `Dependences` guards legality.

## Control Flow

The optimizer receives a candidate schedule node, verifies the matrix multiplication pattern, chooses target-informed micro-kernel and macro-kernel parameters, rewrites the schedule node, and returns the transformed node. If it cannot apply the transformation, it returns null.

## Dependencies

The interface depends directly on ISL schedule nodes and forward-declares LLVM `TargetTransformInfo` plus Polly `Dependences`.

## Integration Points

This is consumed by schedule optimization. It is tied to `ScheduleTreeOptimizer` concepts referenced in comments, including pattern detection, micro-kernel creation, macro-kernel creation, and parameter selection.

## Risks

Pattern recognition must be precise; applying BLIS-specific loop restructuring to non-matmul code is unsafe or unprofitable. The comments explicitly note that packing is still a TODO, so performance may lag a full BLIS design. Row-major layout assumptions must match Polly's memory model.

## Test and Build Signals

Tests should cover recognized and rejected matmul patterns, target parameter effects, dependence-preserving rewrites, and null returns when optimization is impossible. Build failures would show up when ISL schedule-node or TTI APIs change.
