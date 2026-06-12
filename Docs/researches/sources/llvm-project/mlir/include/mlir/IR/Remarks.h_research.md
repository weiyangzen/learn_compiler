# Research: sources/llvm-project/mlir/include/mlir/IR/Remarks.h

## Purpose

`Remarks.h` defines MLIR optimization remark infrastructure. It provides remark identifiers, categories, remark construction, RAII in-flight emission, streamers, emitting policies, a context-owned remark engine, user-facing emitter helpers, and LLVM `DenseMapInfo` support.

## Important APIs/Data Structures

- `RemarkId` is a nonzero unique identifier used to link related remarks.
- `RemarkCategories` holds optional regex strings for all, passed, missed, analysis, and failed categories.
- `RemarkKind` classifies outcomes: unknown, passed, missed, failure, and analysis.
- `RemarkOpts` carries remark name, category, subcategory, function name, and related remark ID.
- `detail::Remark` stores remark metadata, location, arguments, ID, related IDs, and conversion/printing helpers.
- `detail::Remark::Arg` stores key-value arguments and optionally the original `Attribute`.
- `OptRemarkAnalysis`, `OptRemarkPass`, `OptRemarkMissed`, and `OptRemarkFailure` specialize remark kind/severity.
- `detail::InFlightRemark` is an RAII builder that emits on destruction through its owning engine.
- `detail::MLIRRemarkStreamerBase` abstracts streaming.
- `detail::RemarkEmittingPolicyBase` abstracts emission policy and optional query-based linking.
- `detail::RemarkEngine` owns filters, streamer, policy, print-as-diagnostic behavior, and atomic ID generation.
- `RemarkEmittingPolicyAll` emits immediately; `RemarkEmittingPolicyFinal` stores remarks until finalization.
- User helpers include `reason`, `suggest`, `add`, `metric`, and emitters `passed`, `missed`, `failed`, `analysis`.
- `enableOptimizationRemarks` installs remark support in an `MLIRContext`.

## Control Flow

Users call `remark::passed/missed/failed/analysis` with a location and `RemarkOpts`. The helper fetches the remark engine from the location's context. If no engine is installed, it returns an empty `InFlightRemark`. If enabled, the engine creates a typed remark, assigns IDs, applies category filters, and returns an in-flight object. Streamed arguments are appended with `operator<<`, including lazy formatted text. The in-flight object's destructor reports the remark to the engine.

The engine delegates emission to its configured policy. The all policy forwards immediately. The final policy stores remarks in a `DenseSet` and emits them during `finalize`, enabling query-based links between remarks. Streamers receive `detail::Remark` objects and handle actual output.

## Dependencies

The header includes LLVM string, diagnostic, remarks, format, and regex utilities. It includes MLIR diagnostics, context, and value headers. It also uses atomics, optional strings, unique functions, dense sets/maps, locations, attributes, and types.

## Integration Points

- `MLIRContext` owns or exposes the `RemarkEngine`.
- Passes and transformations use the public emitter helpers to report optimization outcomes.
- External output formats integrate by implementing `MLIRRemarkStreamerBase`.
- Emission behavior integrates by implementing `RemarkEmittingPolicyBase`.
- LLVM remark infrastructure is used through `llvm::remarks::Remark` conversion.
- `DenseMapInfo<detail::Remark>` enables storing remarks in LLVM dense containers.

## Risks

- Emission is silent when no engine is installed, so callers must not rely on remark side effects.
- Category filters control visibility; missing categories mean remarks are not emitted.
- RAII emission means moving or destroying `InFlightRemark` controls final reporting timing.
- `RemarkEmittingPolicyFinal` deduplicates/stores remarks using key fields; argument changes may not distinguish otherwise identical remarks.
- The dense-map sentinel implementation creates a static dummy `MLIRContext`, which is suitable for sentinels but should not be confused with real context ownership.
- Linking by ID requires the source remark to have an assigned ID before dependent remarks use it.

## Test/Build Signals

The header is guarded by `MLIR_IR_REMARKS_H`. Build coverage should include context setup, custom streamer/policy implementations, and LLVM remark conversion. Tests should cover category filtering, immediate versus final policies, RAII emission, lazy formatted fields, metric formatting, related remark IDs, query-based linking, `printAsEmitRemarks`, and empty-engine no-op behavior.
