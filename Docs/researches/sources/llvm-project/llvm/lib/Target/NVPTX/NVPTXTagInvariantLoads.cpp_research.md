# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXTagInvariantLoads.cpp

Source group: `group-006543-42f31df460f2`
Grouped report: `Docs/researches/groups/group-006543-42f31df460f2_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXTagInvariantLoads.cpp`
Purpose: tags global loads as invariant when they are provably from constant globals or read-only/noalias/grid-constant kernel pointer parameters.

Key symbols/configuration: `isInvariantLoad`, `markLoadsAsInvariant`, `tagInvariantLoads`, support for both `LoadInst` and `llvm.masked.load`.

Dependencies/integration: uses `getUnderlyingObjects`, kernel detection, `NVVMProperties` grid-constant checks, and writes `MD_invariant_load` metadata. It runs late in optimized IR pipeline.

Risks: analysis is intentionally shallow and local; only global AS loads are considered, and aliasing/write proofs are conservative. Already-tagged loads are skipped.

Study notes: this pass helps later load hoisting/caching decisions by exposing invariance that generic analysis may miss.
