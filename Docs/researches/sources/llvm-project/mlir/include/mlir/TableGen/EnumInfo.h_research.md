# Research: sources/llvm-project/mlir/include/mlir/TableGen/EnumInfo.h

## Purpose
This header declares wrappers for enum definitions and enum cases in MLIR TableGen.

## Important APIs/Data Structures
`EnumCase` exposes symbol, string spelling, integer value, and underlying record. `EnumInfo` exposes subclass checks, whether the enum is also an attribute, optional `Attribute` wrapper, bit-enum state, enum class name, namespace, summary, description, bitwidth, underlying type, utility function names, all cases, specialized attribute generation, base attribute class, specialized attribute class name, and bit-enum printing flags.

## Control Flow
Enum generators read `EnumInfo`, iterate cases, and emit C++ enum classes, string/symbol conversion helpers, max-value helpers, parser/printer code, and optionally specialized enum attributes.

## Dependencies
It depends on `LLVM.h`, TableGen `Attribute.h`, LLVM strings, and TableGen records/def inits.

## Integration Points
Attribute generation, op attribute constraints, parser/printer generation, and documentation use enum metadata from this wrapper.

## Risks
Bit enum printing options affect textual assembly compatibility. Underlying type and bitwidth must be able to represent all case values. Specialized attribute generation must align with the selected base attribute class.

## Test/Build Signals
Tests should generate plain enums, enum attributes, bit enums, custom conversion function names, specialized attributes, max enum helpers, and parser/printer round trips for all cases.
