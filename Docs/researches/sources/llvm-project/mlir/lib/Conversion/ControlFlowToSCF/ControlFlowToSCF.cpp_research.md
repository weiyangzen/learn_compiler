# Research: sources/llvm-project/mlir/lib/Conversion/ControlFlowToSCF/ControlFlowToSCF.cpp

## Purpose
Implements the transformation hooks and pass for lifting unstructured ControlFlow dialect regions into SCF constructs.

## Important APIs/data structures
`ControlFlowToSCFTransformation` provides callbacks required by `transformCFGToSCF`: branch convertibility, structured branch region creation, region terminators, do-while loop creation, CFG switch value generation, CFG switch reconstruction, undef/poison generation, and unreachable terminator creation. `LiftControlFlowToSCF` is the generated pass implementation.

## Control Flow
Conditional branches become `scf.if` with then/else regions. Switches become `scf.index_switch` after casting the i32 flag to index and transferring default/case regions. Loop regions become `scf.while` with a before region condition and after region yield. The pass walks non-empty functions, obtains dominance info, visits nested operations post-order, and applies `transformCFGToSCF` to each region.

## Dependencies
Uses Arith, ControlFlow, Func, SCF, UB dialects, dominance analysis, pass infrastructure, and `mlir/Transforms/CFGToSCF.h`.

## Integration Points
Works at function granularity and is meant to structure regions before conversions that prefer SCF. It synthesizes `ub.poison` for unreachable function results.

## Risks
The unreachable terminator path currently requires a parent `func.func`; other parent ops fail. Switch conversion assumes case values fit signed/unsigned extraction into index-switch cases. Correctness depends on dominance analysis and CFG-to-SCF utility invariants.

## Test/build signals
Tests should exercise `cf.cond_br`, `cf.switch`, loop lifting, no-change analysis preservation, nested regions, empty functions, and failure when an unreachable terminator cannot be created.
