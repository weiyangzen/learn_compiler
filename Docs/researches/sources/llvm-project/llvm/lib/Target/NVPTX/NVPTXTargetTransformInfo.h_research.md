# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXTargetTransformInfo.h

Source group: `group-006543-42f31df460f2`
Grouped report: `Docs/researches/groups/group-006543-42f31df460f2_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXTargetTransformInfo.h`
Purpose: declaration of the NVPTX TTI implementation and its NVPTX-specific policy overrides.

Key symbols/configuration: `NVPTXTTIImpl`, stored `ST`/`TLI`, overrides for branch divergence, flat AS, vectorization legality, register counts/widths, reduction expansion, inline compatibility, inlining threshold multiplier, masked load/store legality, address-space rewrite hooks, launch-bound collection, partial-reduction invalidation, and uniformity.

Dependencies/integration: derives from `BasicTTIImplBase`; used through LLVM’s TTI facade.

Risks: some policies are intentionally approximate, e.g. `getNumberOfRegisters()` returning `1` to suppress heuristics while still enabling vectorizers.

Study notes: this header summarizes the backend’s optimization stance before the detailed logic in the `.cpp`.
