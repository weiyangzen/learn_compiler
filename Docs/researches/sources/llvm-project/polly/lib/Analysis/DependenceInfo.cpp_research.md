# Research: sources/llvm-project/polly/lib/Analysis/DependenceInfo.cpp

## Purpose

`DependenceInfo.cpp` implements Polly's dependence analysis for a SCoP using ISL flow analysis. It computes RAW, WAR, WAW, reduction, and transitive reduction dependences, supports multiple analysis granularities, checks schedule legality/parallelism, and prints or caches dependence results.

## Important APIs/Data Structures

- Command-line options:
  - `polly-dependences-computeout`
  - `disable-polly-legality`
  - `polly-dependences-use-reductions`
  - `polly-dependences-analysis-type`
  - `polly-dependences-analysis-level`
- `AnalysisType`: value-based or memory-based dependence analysis.
- `Dependences::calculateDependences`: main computation.
- `Dependences::addPrivatizationDependences`: widens reduction-related dependences for privatization.
- `buildFlow`: wraps `isl_union_access_info_compute_flow`.
- `collectInfo`: extracts read, must-write, may-write, reduction-tag, and tagged-domain maps from a SCoP.
- `Dependences::isValidSchedule`: checks whether a proposed schedule reverses dependences.
- `Dependences::isParallel`: checks whether a schedule dimension carries dependences.
- `DependenceAnalysis::Result`: lazily stores one `Dependences` object per analysis level.

## Control Flow

The main analysis starts by collecting memory access relations from every `ScopStmt`. Depending on the analysis level, domains are untagged, tagged by array reference, or tagged by memory access. Reduction-like accesses are wrapped specially so reduction dependences can be distinguished from ordinary statement dependences.

`calculateDependences` obtains the SCoP schedule tree, optionally pulls back tags into the schedule, then uses ISL flow analysis. For value-based analysis it computes:

- RAW from reads against must/may writes
- WAW from writes against must/may writes
- WAR using reads as may sources and must writes as kills

For memory-based analysis it computes conservative flows with combined writes and reads as may sources. The computation is guarded by `IslMaxOperationsGuard`; if ISL reports a quota error, dependence maps are cleared to `nullptr` and the error is reset.

Reduction handling builds self-dependences for reduction-like accesses, intersects them with RAW and strict WAW dependences, subtracts actual reductions from RAW/WAW/WAR, adds privatization dependences, records per-access reduction dependences, then unwraps tagged dependences back into statement space and unions them with statement-level dependences.

Schedule validation applies the candidate schedule to dependence domains/ranges, computes deltas, and rejects schedules with non-positive dependence distances. Parallelism checking maps dependences into schedule space, equates outer dimensions, and tests whether positive distance remains in the current dimension.

## Dependencies

The file includes Polly dependence, options, SCoP, GIC helper, ISL tools, and Polly debug headers. It also includes LLVM `Sequence` and debug support plus raw ISL C headers for flow, schedule, map, set, and union operations.

It uses `POLLY_DEBUG`, so debug behavior depends on `PollyDebug.h` and the local `DEBUG_TYPE` value `polly-dependence`.

## Integration Points

This implementation consumes `Scop`, `ScopStmt`, and `MemoryAccess` access relations and schedules. Its results are used through `Dependences::getDependences`, per-access reduction dependence queries, `isValidSchedule`, and `isParallel`. `DependenceAnalysis::Result` allows lazy recomputation per granularity and exposes `abandonDependences` for SCoP mutations.

## Risks

- If ISL operation quota is exceeded, RAW/WAR/WAW become unavailable; callers must check `hasValidDependences`.
- Reduction handling is complex and relies on wrapping/tagging conventions. The code asserts that splitting reduction dependences by wrapped access domains accounts for all transitive reduction dependences.
- `addPrivatizationDependences` contains a FIXME noting that it assumes the identity schedule when removing negative dependences.
- `DependenceAnalysis::Result::abandonDependences` calls `release()` on unique pointers, intentionally abandoning ownership rather than deleting. This is unusual and should be reviewed carefully in lifecycle-sensitive changes.
- Fine-grained tagging assumes statement schedules are available; assertions mention schedules with extension nodes require special handling.

## Test/Build Signals

The file defines hidden command-line options and LLVM statistics/debug output. `print` emits `n/a` when a dependence map is null, which is a visible signal for quota or invalid dependence state. Assertions protect reduction splitting, schedule availability, and duplicate per-access reduction storage.
