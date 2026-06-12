# Research: sources/llvm-project/mlir/include/mlir/Interfaces/DerivedAttributeOpInterface.td

## Purpose
This TableGen file defines `DerivedAttributeOpInterface`, an operation interface for attributes that are logically available on an op but not stored in the op's attribute dictionary. It supports translations and generated ODS accessors that need to distinguish stored attributes from derived ones.

## Important APIs/Data Structures
The interface exposes static `isDerivedAttribute(StringRef name)` and instance `materializeDerivedAttributes() -> DictionaryAttr`. The first answers whether a name corresponds to derived data; the second builds a dictionary containing materialized derived attributes, with null attributes allowed when materialization is unavailable.

## Control Flow
Consumers first check names through the static method, then request a materialized dictionary from a concrete operation instance. The operation implementation controls how derived state is computed from existing operands, types, regions, properties, or stored attributes.

## Dependencies
The file includes `mlir/IR/OpBase.td` and relies on MLIR's op interface TableGen backend. Runtime types referenced by generated declarations include `StringRef` and `DictionaryAttr`.

## Integration Points
ODS-generated op classes, import/export translators, and attribute-printing utilities can use this interface to handle derived attributes uniformly. It complements generated derived-attribute accessors in dialect definitions.

## Risks
Derived attributes are not persisted, so materialization must stay consistent with verifier invariants and with any generated accessors. Returning null attributes for unmaterializable entries is allowed, but consumers must not silently treat those as real stored values. Implementations must also keep `isDerivedAttribute` aligned with `materializeDerivedAttributes`.

## Test/Build Signals
Build signals are generated interface declaration/definition files. Behavioral tests should check that known derived names are detected, unknown names are rejected, materialized dictionaries reflect current op state, and round-trip translators do not confuse derived attributes with stored attributes.
