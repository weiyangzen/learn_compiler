# Research: sources/llvm-project/mlir/test/Target/LLVMIR/Import/import-structs-as-literals.ll

## Purpose
This test verifies the import option that converts LLVM named structs to literal MLIR LLVM struct types.

## Important APIs/Data Structures
It defines a named struct and an opaque struct, then imports globals using `-import-structs-as-literals`. Expected output uses literal `!llvm.struct<(...)>` forms, with opaque struct represented as an empty literal struct.

## Control Flow
The file is declarative and contains only type/global definitions relevant to struct type import.

## Dependencies
It depends on `mlir-translate -import-llvm -import-structs-as-literals -split-input-file`, FileCheck, and LLVM type conversion support.

## Integration Points
Literal struct import affects type identity and round-trip behavior for clients that do not want named struct preservation.

## Risks
Opaque struct handling is risky because an empty literal struct may not carry the same intent as an opaque named type. Named-type users may also depend on identity that this option intentionally removes.

## Test/Build Signals
FileCheck validates that globals use literal struct types rather than named `!llvm.struct<"name", ...>` forms.
