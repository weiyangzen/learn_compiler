# Research: sources/llvm-project/mlir/test/Target/LLVMIR/Import/function-attributes.ll

## Purpose
This comprehensive test validates import of LLVM function, argument, result, visibility, target, and memory-effect attributes.

## Important APIs/Data Structures
It covers linkage and calling convention variants, `dso_local`, memory effects, argument attributes (`sret`, `inalloca`, `allocalign`, `allocptr`, alignment, dereferenceability, sign/zero extension, noalias, nonnull, noundef, nofpclass, range), result attributes, profile entry count, passthrough string attributes, visibility, section, unnamed address, alignment, floating environment attributes, AArch64 SME/ZA attributes, inlining hints, convergence, unwinding, builtin controls, allocsize, and register-related attributes.

## Control Flow
Most sections use declarations or trivial definitions. FileCheck inspects imported function signatures and attributes rather than instruction behavior.

## Dependencies
It depends on `mlir-translate -import-llvm -split-input-file`, FileCheck, and detailed LLVM dialect attribute modeling.

## Integration Points
Function attributes are ABI, optimization, target, and codegen contracts. This file ensures imported functions remain faithful inputs to later MLIR passes and LLVM export.

## Risks
The surface area is large and evolves with LLVM. Unsupported attributes may need passthrough preservation; structured attributes need exact type and field conversion. Misplacing argument/result attributes can break ABI correctness.

## Test/Build Signals
Passing FileCheck checks across all split sections shows that modeled and passthrough attributes are preserved with expected MLIR spelling.
