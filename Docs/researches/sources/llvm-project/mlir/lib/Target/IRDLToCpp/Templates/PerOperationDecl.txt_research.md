# Research: sources/llvm-project/mlir/lib/Target/IRDLToCpp/Templates/PerOperationDecl.txt

## Purpose
Template for generated MLIR operation declarations, adaptors, operand/result/region accessors, builders, create helpers, and type ID declarations.

## Important APIs/data structures
Defines `__OP_CPP_NAME__GenericAdaptorBase`, `__OP_CPP_NAME__GenericAdaptor`, `__OP_CPP_NAME__Adaptor`, the generated op class derived from `::mlir::Op<__OP_TEMPLATE_ARGS__>`, and placeholders for getters/builders.

## Control Flow
Rendered once per `irdl::OperationOp` during declaration generation. `IRDLToCpp.cpp` fills operand/result/region counts, name arrays, op trait template arguments, getter snippets, and builder declarations before rendering.

## Dependencies
Assumes MLIR operation, adaptor, region, attribute, property, builder, and LLVM range utilities are available in the generated include context.

## Integration Points
Pairs with `PerOperationDef.txt`, and its generated op classes are listed in `DialectDef.txt` for dialect registration.

## Risks
The generated structured operand/result mapping assumes one unstructured value per declared item. Attribute handling is skeletal, property storage is empty, and assertion messages mention attributes for operand/result index checks.

## Test/build signals
Compile tests should instantiate generated op classes, adaptors, named accessors, builders, and type IDs. Runtime tests should exercise fixed arity accessors and region accessors.
