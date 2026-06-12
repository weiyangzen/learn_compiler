# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/IR/SPIRVCLOps.td

## Purpose
Defines MLIR TableGen operation specifications for the SPIR-V `OpenCL.std` extended instruction set. The file maps OpenCL-style math, integer, and utility extended instructions into `spirv.CL.*` ops with SPIR-V availability fixed to versions 1.0 through 1.6 and the `Kernel` capability.

## Important APIs/Data Structures
The central abstractions are `SPIRV_CLOp`, `SPIRV_CLUnaryOp`, `SPIRV_CLUnaryArithmeticOp`, `SPIRV_CLBinaryOp`, `SPIRV_CLBinaryArithmeticOp`, `SPIRV_CLTernaryOp`, and `SPIRV_CLTernaryArithmeticOp`. These classes define the extended instruction set name (`OpenCL.std`), opcode numbers, common `Pure` behavior, scalar-or-vector operand/result constraints, and assembly formats. Concrete ops include trigonometric, exponential, logarithmic, rounding, min/max, integer absolute/count-leading-zero, `ldexp`, `pown`, `rootn`, and `printf`.

## Control Flow
There is no runtime control flow in this TableGen file. The generation path is declarative: base classes define common operands/results and each `def` specializes mnemonic, opcode, type constraints, summary, and documentation. `printf` is the main non-pure operation in the file because it writes implementation-defined output and accepts variadic arguments.

## Dependencies
The file includes only `SPIRVBase.td`, relying on SPIR-V dialect base op classes, type predicates, capabilities, versions, and extended-instruction machinery. It does not include `SideEffectInterfaces.td`; purity is represented through traits inherited or supplied by the TableGen definitions.

## Integration Points
These definitions integrate with SPIR-V op generation through `SPIRV_ExtInstOp`. The extended instruction metadata connects MLIR op names such as `spirv.CL.sin` to opcode numbers in `OpenCL.std`. The common assembly formats are parser/printer integration points, while type traits such as `SameOperandsAndResultType` and `AllTypesMatch` drive generated verification.

## Risks
Many ops set `hasVerifier = 0`, so correctness depends on declarative type constraints and the shared extended-instruction infrastructure. Several operations have subtle scalar/vector pairing rules, especially `ldexp`, `pown`, `rootn`, and `printf`. `printf` has variadic operands and observable behavior, so it is riskier than the pure math ops. Opcode numbers are hard-coded; an incorrect number would serialize the wrong extended instruction.

## Test/Build Signals
Successful TableGen generation should produce C++ op declarations/definitions for all `spirv.CL.*` operations and their assembly formats. Useful signals are parse/print coverage for unary, binary, ternary, mixed float-integer, and variadic forms; generated verifier coverage for type matching; and serialization coverage validating the `OpenCL.std` instruction set name and opcode numbers.
