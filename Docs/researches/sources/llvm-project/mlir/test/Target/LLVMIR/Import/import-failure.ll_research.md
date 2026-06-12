# Research: sources/llvm-project/mlir/test/Target/LLVMIR/Import/import-failure.ll

## Purpose
This negative test validates diagnostics for unsupported or malformed LLVM IR/metadata during import.

## Important APIs/Data Structures
It covers unsupported debug variable records, malformed and cyclic TBAA metadata, invalid access groups, malformed loop metadata, duplicated or incompatible loop annotations, unused access groups/scopes, dereferenceability edge cases, invalid datalayout strings, incompatible call/callee types, unsupported EH or blockaddress cases, and malformed module flags.

## Control Flow
Many split sections contain small loops, calls, or EH snippets solely to attach problematic metadata or constructs. The RUN line expects `mlir-translate` to fail and checks warnings/errors on stderr.

## Dependencies
It depends on `not mlir-translate -import-llvm -emit-expensive-warnings -split-input-file`, FileCheck, and precise importer diagnostic text.

## Integration Points
Failure diagnostics are part of the importer contract for unsupported LLVM features. They help frontend and MLIR developers identify why translation cannot proceed.

## Risks
Diagnostic text can be brittle, but the test also protects against accepting invalid metadata silently. Some sections mix warnings and errors, so ordering and source-location reporting matter.

## Test/Build Signals
The expected signal is command failure plus FileCheck-matched warnings/errors, including file or unknown locations where appropriate.
