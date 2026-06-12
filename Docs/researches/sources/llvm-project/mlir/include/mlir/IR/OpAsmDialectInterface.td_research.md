# Research: sources/llvm-project/mlir/include/mlir/IR/OpAsmDialectInterface.td

## Purpose
`OpAsmDialectInterface.td` defines the dialect-level assembly interface for MLIR. It lets dialects participate in alias generation for attributes and types and in declaration, parsing, keying, and printing support for dialect resources embedded in textual IR.

## Important APIs/Data Structures
- `OpAsmDialectInterface` is a `DialectInterface` in the `::mlir` namespace.
- `AliasResult` is exposed as an alias for `OpAsmAliasResult`.
- `getAlias(Attribute, raw_ostream &)` and `getAlias(Type, raw_ostream &)` may provide textual aliases for symbols from any dialect; both default to `NoAlias`.
- `declareResource(StringRef key)` optionally maps a textual resource key to an `AsmDialectResourceHandle`.
- `getResourceKey(const AsmDialectResourceHandle &)` returns a unique key for a resource handle and must be implemented by dialects that define resources.
- `parseResource(AsmParsedResourceEntry &)` is declared for resource entry parsing.
- `buildResources(Operation *, const SetVector<AsmDialectResourceHandle> &, AsmResourceBuilder &)` lets dialects emit resource data while printing IR.

## Control Flow
During printing, the assembly printer asks dialect interfaces for aliases and may stop when a final alias is produced. For dialect resources, parsing declares handles from keys and then calls `parseResource` for resource entries. Printing discovers referenced resources, calls `buildResources`, and uses `getResourceKey` to identify resources in the dialect resource section.

## Dependencies
The file includes `mlir/IR/Interfaces.td`. Generated declarations reference `OpAsmAliasResult`, `Attribute`, `Type`, `raw_ostream`, `FailureOr`, `AsmDialectResourceHandle`, `AsmParsedResourceEntry`, `Operation`, `SetVector`, and `AsmResourceBuilder`.

## Integration Points
This interface is consumed by MLIR textual assembly parsing and printing. Dialects implement it to improve readability through aliases and to serialize external or large dialect-specific resources alongside IR. It complements the op/type/attribute assembly interfaces in `OpAsmInterface.td` and the C++ support types in `OpAsmSupport.h`.

## Risks
Aliases must not contain `.` or end with a numeric digit, so implementations must sanitize generated names. The interface can alias symbols outside the defining dialect, which can create conflicts if multiple dialects produce competing aliases. Resource dialects must implement `getResourceKey`; the default body is unreachable. Resource handles may use keys different from the parsed key, so tests should not assume identity unless the dialect guarantees it.

## Test/Build Signals
Tests should cover alias priority, overridable versus final aliases, invalid alias spellings, resource declaration, resource parsing failures, resource key generation, and printing with referenced resources. C++ compile failures catch incorrect generated method implementations or missing resource support types.
