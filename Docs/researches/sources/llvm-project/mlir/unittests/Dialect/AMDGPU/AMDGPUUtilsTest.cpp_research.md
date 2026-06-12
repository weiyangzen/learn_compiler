# Research: sources/llvm-project/mlir/unittests/Dialect/AMDGPU/AMDGPUUtilsTest.cpp

## Purpose
This file unit-tests AMDGPU chipset utility parsing and comparison semantics.

## Important APIs/Data Structures
The central type is `mlir::amdgpu::Chipset`, especially `Chipset::parse`, `majorVersion`, `minorVersion`, `steppingVersion`, and comparison operators. The tests use `FailureOr<Chipset>` and MLIR `succeeded`/`failed` helpers.

## Control Flow
`Parsing` checks valid strings such as `gfx90a`, `gfx942`, and `gfx1103`. `ParsingInvalid` rejects non-`gfx` prefixes, wrong casing, malformed separators, insufficient digits, non-hex text, and invalid stepping text. `Comparison` verifies equality and ordering by major, minor, and stepping fields.

## Dependencies
The file includes `mlir/Dialect/AMDGPU/Utils/Chipset.h` and GoogleTest.

## Integration Points
It is the direct test surface for chipset identifiers consumed by AMDGPU lowering, feature checks, or target-specific transforms.

## Risks
Chipset strings encode hexadecimal stepping digits, so decimal-only assumptions can regress `gfx90a`. Case sensitivity is explicitly tested.

## Test/Build Signals
The test is built through `MLIRAMDGPUTests`; failures usually indicate a parsing grammar or comparison ordering regression.
