# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/IR/TransformDialect.h

## Purpose
Declares the C++ Transform dialect class, extension mechanism, dialect-owned extension data support, checked registration helpers, and build-only extension wrapper.

## Important APIs/Data Structures
`TransformDialectDataBase` and `TransformDialectData<DerivedTy>` model TypeID-keyed data owned by the dialect. `TransformDialectExtension<DerivedTy, ExtraDialects...>` derives from `DialectExtension` and lets extensions register transform ops, attributes, types, dependent dialects, generated dialects, custom initialization steps, and dialect data initializers. `BuildOnly<DerivedTy>` constructs an extension in build-only mode.

The generated dialect class declaration is included through `TransformDialect.h.inc`, and this header defines template methods such as `addOperationIfNotRegistered`, `addAttributeIfNotRegistered`, `addTypeIfNotRegistered`, and `getOrCreateExtraData`.

## Control Flow
When an extension is constructed, it calls derived `init()`. When applied to a context and Transform dialect, it loads dependent dialects, optionally loads generated dialects unless in build-only mode, and runs initializers. Checked registration avoids duplicate ops/attributes/types and can assert required interfaces under ABI-breaking checks.

## Dependencies
Depends on MLIR dialect, pattern match, TypeID support, LLVM dense/string maps, and generated Transform dialect declarations. It forward-declares or references Transform interfaces indirectly through checks and generated declarations.

## Integration Points
All Transform dialect extensions use this header to inject operations, attributes, types, and metadata. Debug, loop, PDL, SMT, tune, and other extensions are registered through this mechanism. The dialect stores extension data and symbol-library module state declared in `TransformDialect.td`.

## Risks
Duplicate registration detection relies on TypeID and parser function identity for extension attrs/types. Extension initialization order is unspecified for dialect data, so callbacks must append rather than destructively mutate. Build-only mode changes which dialects are loaded and can affect scripts that are parsed but not applied.

## Test/Build Signals
Compile signals include generated dialect include consistency and template instantiation for extensions. Runtime tests should cover duplicate registration diagnostics, extension op/type/attr parsing, build-only extension loading, generated dialect loading, and dialect data sharing across extensions.
