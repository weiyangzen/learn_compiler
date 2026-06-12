# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/NVVMEnums.td

## Purpose
This TableGen file declares NVVM enum attributes used by NVVM operations. It currently defines PTX floating-point rounding modes and saturation modes, each as an integer enum plus an MLIR enum attribute in the NVVM dialect.

## Important APIs/Data Structures
`FPRoundingMode` is an `I32EnumAttr` with cases `NONE`, `RN`, `RM`, `RP`, `RZ`, `RNA`, and `RS`, printed as `none`, `rn`, `rm`, `rp`, `rz`, `rna`, and `rs`. `FPRoundingModeAttr` wraps it as the `nvvm.fp_rnd_mode` attribute with assembly format `<value>`.

`SaturationMode` is an `I32EnumAttr` with cases `NONE`, `SATFINITE`, and `SAT`, printed as `none`, `satfinite`, and `sat`. `SaturationModeAttr` wraps it as `nvvm.sat_mode` and documents PTX conversion semantics for finite saturation and `[0.0, 1.0]` floating saturation behavior.

## Control Flow
The file is declarative. TableGen generates C++ enum definitions, parsing/printing helpers, and attribute wrappers. At runtime, op parsers and verifiers consume these generated attributes for NVVM operations requiring rounding or saturation modes.

## Dependencies
The file includes `NVVMDialect.td` so the enum attributes attach to `NVVM_Dialect`, and `mlir/IR/EnumAttr.td` for enum attribute infrastructure. It relies on generated enum support included by `NVVMDialect.h`.

## Integration Points
These attributes integrate with NVVM op definitions that model PTX/NVVM instructions with rounding or saturation controls. They are also used by generated C++ APIs and parser/printer code for textual MLIR. The saturation description explicitly anchors semantics to PTX ISA conversion behavior, so lowering and verification should align with those target rules.

## Risks
Enum integer values and textual spellings are serialized IR contracts. Changing values can break bytecode/textual compatibility and target lowering. The rounding mode set must remain aligned with PTX-supported modes. Saturation semantics differ for integer and floating destinations; op verifiers must ensure only legal combinations are accepted.

## Test/Build Signals
TableGen build failures will catch malformed enum declarations or missing dialect references. Parser/printer tests should verify round-trip spelling for all rounding and saturation cases. NVVM op verifier/lowering tests should exercise legal and illegal combinations of rounding and saturation attributes, including default or `none` cases.
