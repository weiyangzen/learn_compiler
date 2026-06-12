# Research: sources/llvm-project/mlir/include/mlir/IR/BuiltinLocationAttributes.td

## Purpose
`BuiltinLocationAttributes.td` defines MLIR's builtin location attributes. Locations are mandatory IR metadata, and this file specifies the generated classes for unknown, named, file/line/column/range, callsite, fused, and opaque locations.

## Important APIs/Data Structures
`Builtin_LocationAttr` is the shared base for `LocationAttrDef` entries attached to `Builtin_Dialect`. `CallSiteLoc` stores callee and caller locations and has builders for frame stacks. `FileLineColRange` stores filename plus start/end line and column values with convenience builders for file-only, line-only, line-column, single-line ranges, and full ranges. `FusedLoc` stores multiple child locations and optional metadata. `NameLoc` stores a name plus child location. `OpaqueLoc` stores an external pointer value, `TypeID`, and fallback location with typed `get`, `isa`, and retrieval helpers. `UnknownLoc` provides the canonical unknown location.

## Control Flow
TableGen generates location attribute classes and builders. Builders usually infer context from child locations or string attributes. `FusedLoc::get` can fold or normalize location groups through out-of-line implementation. `OpaqueLoc` serializes through its fallback location because the external pointer is not portable. `UnknownLoc::get` obtains the context-cached unknown location.

## Dependencies
The file includes `AttrTypeBase.td` and `BuiltinDialect.td`. Generated C++ depends on `Location`, `LocationAttr`, `StringAttr`, `MLIRContext`, `TypeID`, `ArrayRef<Location>`, and builtin attribute storage/uniquing infrastructure.

## Integration Points
Builders in `Builders.h` create unknown and fused locations. Parsers/printers use these definitions for `loc(...)` syntax. Diagnostics, operation creation, transformations, bytecode, and textual IR round trips depend on these location forms. `OpaqueLoc` integrates external frontend or tool metadata with MLIR fallback locations.

## Risks
Opaque locations cannot preserve external pointers through serialization, so tools must provide useful fallbacks. File/line range builders pack several arities into one storage representation and can be misused if field ordering drifts. Location information is always present in MLIR, so missing or invalid location registration affects most operation construction and diagnostics.

## Test/Build Signals
Build signals include successful generation of builtin location classes and bytecode encodings. Tests should parse/print every location syntax form, verify callsite frame construction, file/line/range accessor correctness, fused metadata handling, unknown-location caching, opaque typed pointer checks, and serialization behavior that preserves fallback locations.
