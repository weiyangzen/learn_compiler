# Research: sources/llvm-project/mlir/test/lib/Dialect/ArmSME/TestLowerToArmSME.cpp

## Purpose
Defines a test pipeline builder and pass registration for lowering through Arm SME-related conversions. It gives tests a configurable miniature pipeline for Vector/Arith/SCF/ArmSME lowering.

## Important APIs/Data Structures
- `TestLowerToArmSMEOptions` exposes `fuse-outer-products` and `dump-tile-live-ranges`.
- `buildTestLowerToArmSME` appends conversion passes to an `OpPassManager`.
- Uses conversion pass factories for VectorToArmSME, ArithToArmSME, ArmSMEToSCF, ArmSMEToLLVM, VectorToSCF, and SCFToControlFlow.

## Control Flow
Registration wires a pass-pipeline parser that creates options, then `buildTestLowerToArmSME` adds the ordered lowering passes. Optional flags control outer-product fusion and tile live-range dumping.

## Dependencies
- ArmSME, ArmSVE, Vector, Arith, SCF, ControlFlow, LLVM conversion pass headers, Func IR, DialectRegistry, PassManager, and transform passes.

## Integration Points
- Registered by `registerTestLowerToArmSME()` as a test pipeline rather than a single standalone transform pass.
- Used by ArmSME tests that need a reproducible lowering stack.

## Risks
- Pipeline order is the contract; reordering passes can produce different intermediate and final IR.
- Options expose debug-like behavior that affects output and must be reflected in tests.

## Test/Build Signals
Build signal is successful linkage of all conversion factories. Runtime signal is the named test pipeline producing lowered ArmSME/LLVM-compatible IR.
