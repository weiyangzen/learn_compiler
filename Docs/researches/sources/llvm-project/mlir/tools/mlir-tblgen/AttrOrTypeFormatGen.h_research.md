# Research: sources/llvm-project/mlir/tools/mlir-tblgen/AttrOrTypeFormatGen.h

## Purpose
`AttrOrTypeFormatGen.h` declares the public generator hook for producing parser and printer bodies from a custom assembly format on an MLIR attribute or type definition.

## Important APIs/Data Structures
The file forward-declares `mlir::tblgen::AttrOrTypeDef` and declares `generateAttrOrTypeFormat(const AttrOrTypeDef &def, MethodBody &parser, MethodBody &printer)`. `MethodBody` comes from `mlir/TableGen/Class.h` and is the output abstraction that receives generated C++ method code.

## Control Flow
There is no runtime control flow in this header. The declaration is implemented in `AttrOrTypeFormatGen.cpp`, where the format is parsed and code is appended to the supplied parser and printer method bodies.

## Dependencies
The only direct include is `mlir/TableGen/Class.h`, needed for `MethodBody`. The header avoids including the heavier `AttrOrTypeDef` definition by using a forward declaration.

## Integration Points
Attr/type definition generators include this header when they need to lower an ODS `assemblyFormat` field into C++ parser and printer implementations. It is also part of the `mlir-tblgen` binary target through the corresponding `.cpp` file.

## Risks
Because this header exposes a narrow API, most risk is contract-related: callers must pass an `AttrOrTypeDef` with an assembly format and valid `MethodBody` sinks. Changes to the signature would affect attr/type definition generation and any downstream TableGen extensions that call the helper.

## Test/Build Signals
The build signal is successful compilation of `AttrOrTypeFormatGen.cpp` and dependent generators. Behavioral signals come from attr/type ODS tests that exercise generated parser and printer bodies rather than this header directly.
