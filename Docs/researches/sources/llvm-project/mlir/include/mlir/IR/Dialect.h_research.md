# Research: sources/llvm-project/mlir/include/mlir/IR/Dialect.h

## Purpose
`Dialect.h` declares the runtime `mlir::Dialect` abstraction. A dialect groups operations, types, attributes, parsing/printing hooks, verification hooks, materialization hooks, canonicalization patterns, and dialect interfaces within an `MLIRContext`.

## Important APIs/Data Structures
- `Dialect` stores a namespace, `TypeID`, owning `MLIRContext`, unknown-operation/type flags, registered interfaces, and unresolved promised interfaces.
- `ParseOpHook` lets a dialect provide custom operation parsing.
- Core queries include `getContext`, `getNamespace`, `getTypeID`, `allowsUnknownOperations`, and `allowsUnknownTypes`.
- Customization hooks include `getCanonicalizationPatterns`, `materializeConstant`, `parseAttribute`, `printAttribute`, `parseType`, `printType`, `getParseOperationHook`, and `getOperationPrinter`.
- Verification hooks include `verifyRegionArgAttribute`, `verifyRegionResultAttribute`, and `verifyOperationAttribute`.
- Interface APIs include `getRegisteredInterface`, `getRegisteredInterfaceForOp`, `addInterface`, `addInterfaces`, `declarePromisedInterface`, and promise checking/resolution helpers.
- Protected registration helpers include `addOperations`, `addTypes`, `addAttributes`, `allowUnknownOperations`, and `allowUnknownTypes`.
- LLVM `isa`/`cast` support is specialized for dialect classes and dialect interfaces.

## Control Flow
Dialects are constructed and owned by an `MLIRContext` through the registry. Derived dialect constructors register operations, types, attributes, interfaces, and policy flags. During parsing, printing, verification, canonicalization, constant materialization, and interface lookup, MLIR dispatches through the virtual hooks on the loaded dialect. Interface promises can be declared before an extension is loaded; debug builds detect use of promised-but-unimplemented interfaces.

## Dependencies
- Includes `DialectRegistry.h`, `OperationSupport.h`, and `TypeID.h`.
- Uses parser/printer classes, `OpBuilder`, `Attribute`, `Type`, `Location`, `Operation`, `OperationName`, `NamedAttribute`, `RewritePatternSet`, `AbstractType`, `AbstractAttribute`, and uniquer details.
- Friendship with `DialectRegistry` and `MLIRContext` ties dialect construction/ownership to context registration.

## Integration Points
- Every static and dynamic dialect derives from or is represented by this abstraction.
- Generated dialect classes from `DialectBase.td` and dialect `.td` files implement or declare many hooks declared here.
- Operation registration inserts `RegisteredOperationName` records used by parsers, printers, verifiers, and passes.
- Type and attribute registration connects dialect classes with MLIR's storage uniquers.
- Dialect extensions use promised interfaces and later attach implementations through registry extension hooks.

## Risks
- Dialect namespaces must be valid and must prefix operation names; invalid namespaces break parsing and registration.
- `allowUnknownOperations` and `allowUnknownTypes` loosen verification/parsing behavior and can mask missing registrations.
- Interface promise failures are fatal in debug configurations when a promised interface is used before registration.
- Variadic registration uses initializer-list expansion to avoid fold-expression depth limits; changing this mechanically can affect large dialects.
- Virtual parse/print hooks that remain at default unreachable implementations will crash if a dialect advertises but does not implement custom attr/type printing.

## Test/Build Signals
- C++ compilation of generated and handwritten dialect classes validates hook signatures and registration APIs.
- Parser tests exercise dialect namespace lookup, operation hooks, unknown operation/type policy, and attr/type parsing.
- Dialect extension tests should cover promised interfaces and delayed registration.
- Canonicalization and constant materialization tests check dialect-wide hook dispatch.
