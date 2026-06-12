# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/IR/SPIRVGLOps.td

## Purpose
Defines MLIR TableGen operations for the SPIR-V `GLSL.std.450` extended instruction set. The file covers GLSL math, vector, geometric, packing, unpacking, and integer bit-query style operations under `spirv.GL.*`.

## Important APIs/Data Structures
The shared classes are `SPIRV_GLOp`, `SPIRV_GLUnaryOp`, `SPIRV_GLUnaryArithmeticOp`, `SPIRV_GLBinaryOp`, `SPIRV_GLBinaryArithmeticOp`, and `SPIRV_GLTernaryArithmeticOp`. They set the extended instruction set name, opcode numbers, `Shader` capability availability, `Pure` traits for math ops, operand/result type families, and common assembly behavior. Concrete ops include `FAbs`, `SAbs`, trig/hyperbolic/exponential/log ops, min/max/clamp, `Fma`, `FrexpStruct`, `Ldexp`, `FMix`, `Length`, `Distance`, `Cross`, `Normalize`, `Reflect`, `FindILsb`, `FindSMsb`, `FindUMsb`, `Fract`, and pack/unpack ops.

## Control Flow
The file is declarative and has no runtime control flow. Operation generation flows from common base classes to specific op definitions. Most operations are pure component-wise computations; geometric ops combine vector components; pack/unpack ops transform fixed vector/scalar bit layouts.

## Dependencies
The file includes `SPIRVBase.td` and `SideEffectInterfaces.td`. It relies on SPIR-V type predicates for floats, integers, vectors of specific length/type, structs, and common MLIR type-matching traits.

## Integration Points
`SPIRV_ExtInstOp` connects each op to `GLSL.std.450` and a numeric opcode. Generated parser/printer support comes from assembly formats; ternary arithmetic ops request custom assembly format handling. `SPIRVGLCanonicalization.h` provides a separate opt-in hook for canonicalizations involving these ops.

## Risks
The file uses many hard-coded opcode numbers and many ops set `hasVerifier = 0`, so declarative type traits must be accurate. Some ops have specialized structural requirements, including `FrexpStruct` result members, `Ldexp` float/integer pairing, `Length` scalar result from vector element type, and pack/unpack fixed widths. GL availability is tied to `Shader`; using canonicalization or lowering into these ops in other environments is a risk.

## Test/Build Signals
Build should generate all `spirv.GL.*` op classes and their extended-instruction metadata. Tests should cover parse/print for common unary/binary/ternary formats, custom ternary assembly, geometric result typing, struct result typing for `FrexpStruct`, fixed-width pack/unpack constraints, and serialization to `GLSL.std.450` opcode numbers.
