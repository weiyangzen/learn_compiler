# Research: sources/llvm-project/mlir/lib/Dialect/DLTI/DLTI.cpp

## Purpose
This file implements the DLTI dialect: data layout and target information attributes, parsing/printing/verification utilities, data layout spec combination, hierarchical DLTI queries, and dialect-level operation attribute verification.

## Important APIs/data structures
Implemented attributes include `DataLayoutEntryAttr`, `MapAttr`, `DataLayoutSpecAttr`, `TargetDeviceSpecAttr`, and `TargetSystemSpecAttr`. Utility APIs include `parseKeyValuePair`, `parseAngleBracketedEntries`, `printAngleBracketedEntries`, `verifyEntries`, `overwriteDuplicateEntries`, `combineOneSpec`, `DataLayoutSpecAttr::combineWith`, and `dlti::query`. `TargetDataLayoutInterface` implements `DataLayoutDialectInterface` for DLTI data layout entries.

## Control flow
Parsing accepts either inline `key = value` entries or explicit `#dlti.dl_entry` attributes, with type keys enabled only for attributes that allow them. Verification checks non-null keys/values, non-empty string keys, duplicate keys, and whether type keys are allowed. Spec combination buckets entries by type and string identifier, combines identifier entries through dialect interfaces or the conservative default combiner, asks type interfaces whether type entries are compatible, then overwrites duplicate entries in order. Querying walks from an operation to its ancestors, finds the nearest attribute implementing `DLTIQueryInterface`, and repeatedly queries through the requested key path, producing detailed diagnostics on missing keys or non-queryable intermediate attributes.

## Dependencies
The implementation uses MLIR IR builders, builtin attributes/types/ops, dialect implementation support, data layout interfaces, and LLVM `MapVector`/`TypeSwitch`. Generated dialect and attribute definitions are included from `DLTIDialect.cpp.inc` and `DLTIAttrs.cpp.inc`.

## Integration points
`DLTIDialect::initialize` registers generated attributes and adds `TargetDataLayoutInterface`. `verifyOperationAttribute` validates dialect-owned attributes such as `dlti.dl_spec`, `dlti.target_system_spec`, and `dlti.map`, and delegates module data layout verification to the data layout verifier. Public `dlti::query` functions are used by transform ops and other consumers that need target layout/device information from nearby IR.

## Risks
Compatibility behavior depends on loaded dialect interfaces; unloaded dialects fall back to a conservative identical-entry combiner for string-key entries. Type-key entries assert that builtin types are not used as data layout keys in the type-specific path. Query diagnostics use the closest queryable ancestor, so missing attributes or non-queryable intermediate values can be confusing if callers supply long key paths. Verification allows several known data layout keys without validating value type beyond endianness.

## Test/build signals
The file builds as part of `MLIRDLTIDialect`. Parser/printer round trips for `#dlti.dl_entry`, `#dlti.map`, `#dlti.dl_spec`, device specs, and system specs are important. Data layout tests should cover duplicate keys, type-key rejection in device specs, spec combination compatibility, known data layout entry verification, and failing/succeeding `dlti::query` paths.
