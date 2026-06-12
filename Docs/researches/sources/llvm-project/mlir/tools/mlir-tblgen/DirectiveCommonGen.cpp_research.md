# Research: sources/llvm-project/mlir/tools/mlir-tblgen/DirectiveCommonGen.cpp

## Purpose
`DirectiveCommonGen.cpp` generates common MLIR ODS enum attribute declarations from directive TableGen sources, primarily OpenMP/OpenACC directive and clause metadata.

## Important APIs/Data Structures
The generator registers `gen-directive-decl` and requires `--directives-dialect`. `emitDecls` iterates `Clause` records, uses LLVM `DirectiveEmitter` wrappers `Clause` and `EnumVal`, and emits `I32EnumAttrCase`, `I32EnumAttr`, and `EnumAttr` definitions for clauses with fixed allowed values.

## Control Flow
`emitDecls` first validates that a target dialect was provided. It reads `DirectiveLanguage` records for the C++ namespace, then scans all `Clause` records. Clauses without values are skipped. For each user-visible clause value, it emits an enum case definition, collects case def names, emits the enum attribute with namespace and `genSpecializedAttr = 0`, lowercases the mnemonic, and emits the dialect-specific `EnumAttr`.

## Dependencies
The file depends on `mlir/TableGen/GenInfo.h`, LLVM command-line and raw stream support, `llvm/TableGen/DirectiveEmitter.h`, TableGen records, and diagnostics.

## Integration Points
Generated ODS snippets are consumed by MLIR dialect TableGen files for directive dialects. The output expects a dialect TableGen symbol such as `<dialect>_Dialect` and feeds into the enum generators in this directory.

## Risks
The generator assumes at least one `DirectiveLanguage` record and that clauses with values define `enumClauseValue`. It emits only user-visible values. Formatting and naming are derived from directive metadata, so upstream directive schema changes can break generated ODS or downstream enum generation.

## Test/Build Signals
Build coverage is through `mlir-tblgen`. Functional signals include `-gen-directive-decl --directives-dialect=<name>` tests using directive records with allowed clause values and verifying the emitted enum attr cases and namespace.
