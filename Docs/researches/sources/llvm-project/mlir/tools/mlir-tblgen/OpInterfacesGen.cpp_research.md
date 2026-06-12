# Research: sources/llvm-project/mlir/tools/mlir-tblgen/OpInterfacesGen.cpp

## Purpose
`OpInterfacesGen.cpp` generates C++ declarations, C++ definitions, and markdown documentation for MLIR attribute, operation, and type interfaces described in TableGen. It emits the interface wrapper class, concept/model traits, fallback/external model helpers, trait declarations, base-interface forwarding, and documentation for interface methods.

## Important APIs and Data Structures
- `InterfaceGenerator`: base generator with `emitInterfaceDefs`, `emitInterfaceDecls`, and `emitInterfaceDocs`, plus helpers for concepts, models, traits, declarations, and definitions.
- `AttrInterfaceGenerator`, `OpInterfaceGenerator`, `TypeInterfaceGenerator`: configure `InterfaceGenerator` for `::mlir::Attribute`, `::mlir::Operation *`, and `::mlir::Type` respectively.
- `InterfaceGenRegistration<GeneratorT>`: registers three mlir-tblgen actions for each interface kind: declarations, definitions, and docs.
- `emitCPPType`: prints a C++ type and conditionally adds a separating space.
- `emitMethodNameAndArgs`: emits a method name, argument list, optional concept/value arguments, and optional `const` qualifier.
- `getAllInterfaceDefinitions`: collects records derived from `<Kind>Interface`, excludes `Declare<Kind>InterfaceMethods`, and ignores records not defined in the top-level TableGen file.
- TableGen wrappers: `mlir::tblgen::Interface`, `InterfaceMethod`, and `OpInterface`.

## Control Flow
The static registrations at the bottom instantiate generators for `attr`, `op`, and `type`. Each registration creates `gen-*-interface-decls`, `gen-*-interface-defs`, and `gen-*-interface-docs` commands that construct the appropriate generator and call the relevant emit method.

Declaration generation sorts interface definitions by TableGen record ID to preserve source order. It first forward-declares every interface, then emits each full interface declaration, trait declaration, and model method definition. The generated declaration contains a `detail::<Name>InterfaceTraits` struct with a `Concept`, `Model`, `FallbackModel`, and `ExternalModel`; a public interface class deriving from `AttributeInterface`, `OpInterface`, or `TypeInterface`; optional `classof`; inherited base interface conversion; method declarations; and extra declarations from TableGen fields.

Definition generation emits method definitions for each interface and its base interfaces. Public wrapper methods forward through `getImpl()` to concept function pointers or base interface concept pointers.

Model method definition generation emits template methods for `Model`, `FallbackModel`, and default `ExternalModel` methods. Methods either use explicit TableGen bodies, forward to concrete entity methods, or use default implementation snippets with the configured `FmtContext`.

Documentation generation emits a generated-file marker, a heading for the interface base type, and per-interface sections listing method signatures, descriptions, and notes for methods that must be implemented by users.

## Dependencies
- Local generator helpers: `CppGenUtilities.h` and `DocGenUtilities.h`.
- MLIR TableGen APIs: `Format.h`, `GenInfo.h`, `Interfaces.h`.
- LLVM TableGen and support APIs: `CodeGenHelpers.h`, `TableGenBackend.h`, `Record.h`, `Error.h`, `SmallVector`, `StringExtras`, `formatv`, `raw_ostream`.
- Uses the global LLVM TableGen source manager to filter definitions to the main TableGen file.

## Integration Points
- Provides mlir-tblgen commands:
  - `gen-attr-interface-decls`, `gen-attr-interface-defs`, `gen-attr-interface-docs`
  - `gen-op-interface-decls`, `gen-op-interface-defs`, `gen-op-interface-docs`
  - `gen-type-interface-decls`, `gen-type-interface-defs`, `gen-type-interface-docs`
- Generated declarations integrate with MLIR's interface runtime templates: `AttributeInterface`, `OpInterface`, `TypeInterface`, and `detail::InterfaceMap`.
- TableGen method fields such as body, default implementation, extra declarations, extra classof, verification code, base interfaces, and descriptions directly shape generated C++ and docs.
- Operation interfaces can emit `verifyTrait` or `verifyRegionTrait` from the `verify` field; explicit interface methods named `verifyTrait` are rejected.

## Risks
- Generated C++ depends heavily on string snippets from TableGen. Invalid bodies, default implementations, or extra declarations can produce uncompilable output.
- Base interface support assumes base concepts are registered in the interface map; generated initialization asserts if a required base is missing.
- Filtering to the top-level TableGen file means included interface definitions are intentionally skipped, which can surprise users expecting transitive emission.
- `emitCPPType` assumes non-empty type strings and inspects `type.back()`.
- The generated `FallbackModel` and `ExternalModel` call patterns differ for static and non-static methods; changes to method metadata can break forwarding signatures.

## Test/Build Signals
- Build signal: generated interface declarations and definitions should compile for attribute, operation, and type interface TableGen inputs.
- Generator signal: each registered `gen-*-interface-*` action should produce deterministic output ordered by source record ID for declarations.
- Runtime/compile signal: interfaces with base interfaces should successfully initialize base concept pointers and support implicit conversion to base interfaces.
- Negative signal: a TableGen interface method named `verifyTrait` should produce a fatal diagnostic instructing use of the `verify` field.
- Documentation signal: `gen-*-interface-docs` output should include method signatures, descriptions, and required-implementation notes for methods without bodies.
