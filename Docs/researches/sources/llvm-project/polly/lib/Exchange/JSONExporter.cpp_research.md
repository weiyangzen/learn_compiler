# Research: sources/llvm-project/polly/lib/Exchange/JSONExporter.cpp

## Purpose
This file exports Polly SCoPs to JSCOP JSON files and imports edited JSCOP files back into a `Scop`, enabling external schedule, context, array, and access transformations.

## Important APIs/data structures
Key helpers include `getFileName`, `exportArrays`, `getJSON`, `exportScop`, `importContext`, `importSchedule`, `importAccesses`, `areArraysEqual`, `parseTextType`, `importArrays`, `importScop`, `runImportJSON`, and `runExportJSON`. It uses LLVM JSON, `ToolOutputFile`, `MemoryBuffer`, Polly `Scop`, `ScopStmt`, `MemoryAccess`, `ScopArrayInfo`, `Dependences`, and isl sets/maps.

## Control flow
Export builds a JSON object with name, context, location, arrays, statements, schedules, and accesses, then writes `<function>___<scop>.jscop`. Import reads and parses the file, validates and installs a new context, parses per-statement schedules while preserving tuple IDs and parameter IDs, checks schedule legality against dependences, imports or creates arrays, and imports access relations after compatibility, element-type, alignment, parameter, tuple-ID, and domain checks. Successful import abandons cached dependences.

## Dependencies
The file depends on Polly dependence analysis, SCoP location helpers, LLVM support libraries, DataLayout, and isl parser/equality/domain APIs. It is controlled by `polly-import-jscop-dir`, `polly-import-jscop-postfix`, and `polly-print-import-jscop`.

## Integration points
`runExportJSON` and `runImportJSON` are invoked by Polly exchange passes. Imported access relations are later consumed by code generation through `MemoryAccess::hasNewAccessRelation` and `IslNodeBuilder::createNewAccesses`.

## Risks
The import path mutates the SCoP incrementally and documents that failure can leave invalid information. JSON type assumptions use `getAsObject` and `getString` in places where malformed JSON can assert or crash. Array dimensionality changes are only partially checked. Special alignment forbids expanding accessed memory, but default alignment accesses can still be semantically risky if edited incorrectly.

## Test/build signals
Tests should cover round-trip export/import, malformed JSON, missing keys, illegal dependence-changing schedules, array creation and heap allocation flag, access relation remapping, scalar access handling, alignment restrictions, and recomputation of dependences after successful import.
