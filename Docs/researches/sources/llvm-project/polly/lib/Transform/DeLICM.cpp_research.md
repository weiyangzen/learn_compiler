# Research: sources/llvm-project/polly/lib/Transform/DeLICM.cpp

## Purpose

`DeLICM.cpp` implements Polly's DeLICM/DePRE transformation. It tries to remove scalar loop-carried dependencies introduced by LICM or GVN PRE by mapping scalar values and PHIs back onto compatible array elements when lifetime and content knowledge prove this is legal.

## Important APIs and Data Structures

- Public APIs are `polly::runDeLICM(Scop &S)` and `polly::isConflicting(...)`.
- Options include `polly-print-delicm`, `polly-delicm-max-ops`, `polly-delicm-overapproximate-writes`, `polly-delicm-partial-writes`, and `polly-delicm-compute-known`.
- `Knowledge` represents occupied, unused, known-content, and written zones over array elements and time intervals.
- `DeLICMImpl` derives from `ZoneAlgorithm` and owns original/current knowledge plus mapping statistics.
- Helpers compute reaching overwrites, scalar reaching overwrites, and expanded mappings.

## Control Flow

`runDeLICM` obtains `LoopInfo`, constructs `DeLICMImpl`, computes zone/lifetime knowledge, greedily collapses mappable scalar value and PHI storage into unused compatible array elements, optionally prints the result, and reports whether mappings changed the SCoP. For a candidate mapping, the implementation computes scalar uses and lifetimes, translates them into element-zone knowledge, checks for conflicts against the current zone, applies the mapping to `MemoryAccess` relations, and updates knowledge.

## Dependencies

The file depends on `ScopInfo`, `ZoneAlgo`, ISL tools/streaming helpers, `GICHelper`, Polly debug/options, LLVM statistics, and `LoopInfo` through the `Scop`. It also uses ISL sets and maps extensively for schedule, scatter, element, and lifetime spaces.

## Integration Points

The pass runs after SCoP construction and before later simplification/code generation. `RegisterPasses.cpp` enables it through the default Polly pipeline when `polly-enable-delicm` is true. Its changes affect SCoP memory accesses, scalar writes, PHI writes, and downstream dependence/codegen behavior.

## Risks

Legality depends on exact lifetime and known-content modeling. Under-approximating occupied zones or missing conflicting writes could reuse storage while a value is still needed. Over-approximation preserves safety but loses optimization opportunities. ISL operation quotas can abort analysis. Mapping escaping values or PHIs with incoming edges from outside the SCoP is intentionally rejected because code generation cannot reload them correctly.

## Test and Build Signals

Tests should exercise value-scalar mapping, PHI-scalar mapping, escaping scalars, external PHI incoming blocks, partial-write policy, known-content conflicts, max-operation quota, and printed DeLICM diagnostics. Statistics such as mapped values, mapped PHIs, targets mapped, and modified SCoPs provide runtime signals.
