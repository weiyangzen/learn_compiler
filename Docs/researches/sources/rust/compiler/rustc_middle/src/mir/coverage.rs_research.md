# Research: sources/rust/compiler/rustc_middle/src/mir/coverage.rs

## Purpose
This file defines MIR coverage instrumentation metadata, counter/expression identifiers, mapping records, and node-flow data used by coverage graph analysis and codegen.

## Important APIs/Data Structures
Newtype indices include `BlockMarkerId`, `CounterId`, `ExpressionId`, and `BasicCoverageBlock`. `CovTerm` can be zero, a physical counter, or an expression. `CoverageKind` marks MIR statements as span markers, block markers, or virtual counters. `Op` models add/subtract expression operations. `Expression`, `MappingKind`, `Mapping`, `FunctionCoverageInfo`, `CoverageInfoHi`, `BranchSpan`, `CoverageIdsInfo`, and `NodeFlowData<Node>` capture per-function and codegen coverage data.

## Control Flow
The file mostly defines data. `Debug` implementations format terms and coverage kinds compactly. `Op::is_add` and `is_subtract` are convenience predicates. Coverage passes create block markers during THIR-to-MIR, refine MIR CFGs into basic coverage blocks, then later lower virtual counters and mappings into physical counters or expressions.

## Dependencies
The module depends on `FxIndexMap`, `IndexVec`, index newtypes, `Span`, and rustc encoding/stable-hashing derives.

## Integration Points
MIR construction inserts markers and `CoverageInfoHi`. The `InstrumentCoverage` pass consumes high-level info and produces `FunctionCoverageInfo`. Codegen consumes `CoverageIdsInfo`, mappings, counters, and expressions for LLVM coverage emission.

## Risks
Counter and expression ids are local to functions before inlining; after inlining, consumers must use source scopes to interpret them. Marker statements must be erased before final codegen when appropriate. Coverage graph BCB ids are opaque after instrumentation, so stale assumptions about the graph shape are risky.

## Test/Build Signals
Coverage instrumentation tests should verify counters, branch mappings, inlined coverage IDs, span markers, block marker erasure, and expression generation. Encoding/stable-hashing derives signal query and metadata compatibility.
