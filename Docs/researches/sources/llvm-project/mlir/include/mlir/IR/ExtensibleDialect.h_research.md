# Research: sources/llvm-project/mlir/include/mlir/IR/ExtensibleDialect.h

## Purpose
`ExtensibleDialect.h` declares the runtime extension mechanism for MLIR dialects. It allows operations, attributes, and types to be defined and registered after program startup instead of only through statically generated dialect classes. This supports dynamic dialects, extensible static dialects, runtime parsing/printing hooks, verification callbacks, folding/canonicalization hooks for dynamic operations, and lookup of runtime definitions by name or `TypeID`.

## Important APIs/Data Structures
- `DynamicAttrDefinition` stores a runtime attribute name, owning `ExtensibleDialect`, verifier, parameter parser, parameter printer, context pointer, and self-owned `TypeID`.
- `DynamicAttr` is the concrete dynamic attribute class, backed by `detail::DynamicAttrStorage`, with `get`, `getChecked`, `getAttrDef`, `getParams`, `parse`, `print`, and dynamic `isa` helpers.
- `DynamicTypeDefinition` and `DynamicType` mirror the attribute path for runtime-defined types.
- `DynamicOpTrait`, `DynamicOpTraitList`, `DynamicOpTraitImpl`, and predefined `DynamicOpTraits::IsTerminator`/`NoTerminator` let runtime operations participate in trait checks and verification.
- `DynamicOpDefinition` derives from `OperationName::Impl` and stores verification, region verification, parse/print, fold, canonicalization, default-attribute, and trait hooks.
- `ExtensibleDialect` derives from `Dialect` and owns maps from `TypeID` and name to dynamic type/attribute definitions, plus registration APIs for dynamic ops/types/attrs.
- `DynamicDialect` is a fully runtime-defined dialect that extends `ExtensibleDialect` and overrides type/attribute parsing and printing.

## Control Flow
Clients create a dynamic definition with a static `get` factory, configure callbacks, then register it with an `ExtensibleDialect`. Registration installs the definition in dialect-owned maps and, for attrs/types/ops, into the appropriate MLIR uniquing or operation-name registry. When parsing a dynamic type or attribute, the dialect resolves the unqualified name, invokes the registered parser to collect attribute parameters, verifies them, and constructs the uniqued `DynamicType` or `DynamicAttr`. Dynamic operation dispatch flows through `OperationName::Impl`: parse, print, verification, trait checks, fold hooks, canonicalization population, and default attribute population call the stored callbacks.

## Dependencies
The header includes `Dialect.h`, `DialectInterface.h`, `MLIRContext.h`, `OpDefinition.h`, `OperationSupport.h`, and `TypeID.h`, plus LLVM containers and error handling. It names `AsmParser`, `AsmPrinter`, `OpAsmParser`, `OpAsmPrinter`, `OperationState`, `RewritePatternSet`, `NamedAttrList`, `PropertyRef`, and storage structs implemented elsewhere.

## Integration Points
This file integrates with `MLIRContext` dialect loading, `Dialect` parsing/printing virtual hooks, type and attribute storage uniquers, `OperationName` registration, operation verification, canonicalization infrastructure, and MLIR assembly. The LLVM `isa_impl` specializations make `isa<ExtensibleDialect>` and `isa<DynamicDialect>` work on base `Dialect` references.

## Risks
Dynamic definitions rely on callback correctness and lifetime management. Parser/printer callbacks parse only parameters, so callers must handle names consistently. Dynamic operations currently report fatal errors or no-ops for property support, so property-based APIs are not generally available. Runtime traits must return `TypeID`s matching the static trait they emulate, or `hasTrait` and verification behavior diverge. Unregistered or late-registered dynamic constructs can make diagnostics and parser behavior difficult to reason about.

## Test/Build Signals
Compile-time signals include missing callback signatures, `OperationName::Impl` override mismatches, or incomplete dynamic storage definitions. Runtime tests should register dynamic attrs/types/ops, parse and print them, verify invalid parameters, check name and `TypeID` lookup, exercise dynamic terminator traits, and ensure dynamic operation fold/canonicalization/default-attribute callbacks are called. Tests should also cover unsupported property paths so fatal or failure behavior remains explicit.
