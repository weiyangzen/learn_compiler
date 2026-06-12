# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/IR/SPIRVIntelExtOps.td

## Purpose
Defines Intel-specific SPIR-V extension operations for bfloat16 conversion, tensor-float32 rounding, split barriers, and masked gather/scatter.

## Important APIs/Data Structures
Concrete ops include `INTEL.ConvertFToBF16`, `INTEL.ConvertBF16ToF`, `INTEL.RoundFToTF32`, `INTEL.ControlBarrierArrive`, `INTEL.ControlBarrierWait`, `INTEL.MaskedGather`, and `INTEL.MaskedScatter`. The shared `SPIRV_IntelSplitBarrierOp` class defines execution scope, memory scope, and memory semantics operands. Masked gather/scatter use vector-of-pointer operands, `i32` alignment, vector masks, and numerical vector data.

## Control Flow
The conversion ops are component-wise value transformations. Split barrier ops model arrival and waiting at a control barrier, with optional memory-barrier semantics. Masked gather reads from lanes whose masks are active and fills inactive lanes; masked scatter writes active lanes to a vector of pointers.

## Dependencies
The file relies on Intel vendor op definitions and SPIR-V base types from the includer context. Availability clauses reference Intel extensions: bfloat16 conversion, tensor-float32 conversion, split barrier, and masked gather/scatter. It uses scope and memory semantics attributes plus vector/pointer type predicates.

## Integration Points
Conversion ops use `SameOperandsAndResultShape` and simple `:` `to` assembly. Split barriers share a compact assembly of execution scope, memory scope, and memory semantics. Masked gather/scatter use `TypesMatchWith` expressions to derive pointer pointee/result element relationships and mask/result shape relationships.

## Risks
Intel extension operations are vendor-specific and capability-gated; using them outside supported target environments is invalid. Masked gather/scatter have nested vector-of-pointer type constraints that are easy to break. Alignment is represented as an `i32` SSA value, so semantic alignment validity needs verification beyond syntax. Split barriers have uniformity and memory-ordering semantics that are not fully enforceable by TableGen traits.

## Test/Build Signals
Build should generate Intel vendor op classes and type-matching verifier code. Tests should cover conversion width constraints, split barrier assembly and capability metadata, masked gather/scatter pointer element matching, mask shape matching, and parse/print round trips for all Intel extension forms.
