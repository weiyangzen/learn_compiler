# Research: sources/llvm-project/mlir/lib/IR/Remarks.cpp

## Purpose
`Remarks.cpp` implements MLIR optimization remark construction, filtering, printing, streaming, and emission policy handling. It bridges MLIR locations, values, types, and attributes to LLVM remark records and optional MLIR diagnostic remarks.

## Important APIs/data structures
- `Remark` stores kind, category/subcategory/name/function/location/id/related ids, and `Arg` key-value entries.
- `Remark::Arg` can be built from string-like values, `Value`, `Type`, or `Attribute`, with printable string storage and optional attribute retention.
- `InFlightRemark` reports its held remark to the owning `RemarkEngine` on destruction.
- `RemarkEngine` owns filters, streamer, emitting policy, and `printAsEmitRemarks` behavior.
- Emission APIs include `emitOptimizationRemark`, `emitOptimizationRemarkMiss`, `emitOptimizationRemarkFailure`, and `emitOptimizationRemarkAnalysis`.
- Policies include `RemarkEmittingPolicyAll` and `RemarkEmittingPolicyFinal`.
- `enableOptimizationRemarks` installs a configured `RemarkEngine` on an `MLIRContext`.

## Control Flow
Remark printing sorts arguments by key, quotes values containing spaces, commas, or braces, and optionally prints file-line-column locations. `generateRemark` converts MLIR remark state to `llvm::remarks::Remark`, using file/line/column when available and `<unknown file>` otherwise. `RemarkEngine::emitIfEnabled` checks the relevant regex filter before creating an in-flight remark with a generated id. Reporting goes through the configured policy; `reportImpl` streams the remark and optionally emits an MLIR diagnostic remark.

Filter construction combines `all` and category-specific regex strings, anchors the whole expression unless already anchored, validates it, and stores optional regex filters per kind. The final emitting policy postpones remarks, builds id-to-remark and child-id sets during finalization, emits parent remarks first, then immediately emits related child remarks while avoiding duplicate top-level child emission.

## Dependencies
The file depends on MLIR remarks, builtin attributes, diagnostics, values, locations, and types. It uses LLVM string utilities, regex, remarks data structures, dense maps/sets, string streams, and logical results.

## Integration Points
`MLIRContext` owns the `RemarkEngine`; passes or transformations can emit remarks through the context. Remark streamers integrate with LLVM optimization remark output. Optional diagnostic emission lets remarks appear through MLIR diagnostic handlers. Related-remark IDs allow grouped final output.

## Risks
Invalid regex filters currently produce `std::nullopt` without surfacing the validation error in this file, effectively disabling that filter. `RemarkEngine::report(const Remark &&)` only reports when a policy is installed; initialization must provide one. `InFlightRemark` reports in its destructor, so move/lifetime semantics matter. Final policy grouping depends on remark ids and related ids being assigned consistently.

## Test/build signals
Tests should cover filter matching and anchoring, all remark kinds, diagnostic printing mode, LLVM streamer output, file and unknown locations, argument sorting/quoting, and final policy grouping of related remarks. Build signals include linkage with LLVM remarks support and context-level remark engine installation.
