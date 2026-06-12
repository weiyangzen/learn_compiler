# Research: sources/llvm-project/mlir/include/mlir/IR/DialectBase.td

## Purpose
`DialectBase.td` defines the TableGen `Dialect` record used by ODS to generate dialect C++ declarations, definitions, hooks, and metadata.

## Important APIs/Data Structures
- `Dialect` record fields include `name`, `summary`, `description`, `dependentDialects`, `discardableAttrs`, `cppNamespace`, and `extraClassDeclaration`.
- Boolean hook flags include `hasConstantMaterializer`, `hasNonDefaultDestructor`, `hasOperationAttrVerify`, `hasRegionArgAttrVerify`, `hasRegionResultAttrVerify`, `hasOperationInterfaceFallback`, `hasCanonicalizer`, and `isExtensible`.
- Parser/printer generation flags include `useDefaultAttributePrinterParser` and `useDefaultTypePrinterParser`.

## Control Flow
Dialect ODS files subclass or instantiate this record and set fields. TableGen dialect backends read the flags to decide which virtual hooks to declare, which default implementations to generate, which dependent dialects to load, how to place generated code in C++ namespaces, and whether runtime extensibility is enabled.

## Dependencies
- Includes `mlir/IR/Utils.td`.
- Generated C++ targets integrate with the runtime `mlir::Dialect` class declared in `Dialect.h`.
- `discardableAttrs` records require generated helper code that manages discardable operation attributes in a type-safe way.

## Integration Points
- Dialect definitions throughout MLIR use this base to generate dialect classes and docs.
- Builtin dialect generation in the local CMake file uses `BuiltinDialect.td`, which builds on this schema.
- Flags here must match the hooks implemented by handwritten dialect C++ code.

## Risks
- Setting a `has*` flag without providing the corresponding implementation produces link or compile failures.
- Enabling default attribute/type parser-printer generation requires individual attr/type definitions to provide compatible generated dispatch.
- Incorrect `cppNamespace` can put generated declarations in a namespace that does not match handwritten implementation files.
- `dependentDialects` affects dialect construction-time loading and can introduce unwanted dependencies or missing extension availability.

## Test/Build Signals
- TableGen dialect declaration/definition generation is the primary build signal.
- C++ compilation and linking catch mismatches between `has*` flags and implementations.
- Parser/printer tests validate default generated attr/type dispatch when those flags are enabled.
