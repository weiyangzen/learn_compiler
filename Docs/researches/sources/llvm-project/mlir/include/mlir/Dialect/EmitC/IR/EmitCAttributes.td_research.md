# Research: sources/llvm-project/mlir/include/mlir/Dialect/EmitC/IR/EmitCAttributes.td

## Purpose
Defines EmitC dialect attributes and enum attributes used by EmitC operations.

## Important APIs/Data Structures
Important definitions include `EmitC_Attr`, `EmitC_CmpPredicateAttr`, `EmitC_ClassTypeAttr`, `EmitC_OpaqueAttr`, and `EmitC_OpaqueOrTypedAttr`. The opaque attribute stores raw C/C++ spelling, and enum attrs encode comparison predicates and class kinds.

## Control Flow
TableGen generates enum declarations/definitions and attribute classes. Ops reference these attrs for comparisons, class declarations, opaque constants, and typed attribute constraints.

## Dependencies
Depends on EmitC base, MLIR attribute/type TableGen support, and enum attr support.

## Integration Points
Generated attributes are included by `EmitC.h` and used throughout `EmitC.td` operation definitions.

## Risks
Opaque strings can bypass semantic validation and must be handled carefully by printers/emitters. Enum value changes affect textual IR compatibility.

## Test/Build Signals
Build signals include generated `EmitCEnums.*.inc` and `EmitCAttributes.*.inc`. Tests should parse/print opaque attrs, enum attrs, and ops that constrain attributes to opaque-or-typed values.
