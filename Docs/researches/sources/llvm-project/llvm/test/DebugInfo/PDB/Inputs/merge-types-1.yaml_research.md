# Research: sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/merge-types-1.yaml

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/merge-types-1.yaml`
- Purpose: first half of a TPI-only merge test for recursive pointer chains, arg lists, procedures, and unique forward references.
- Important symbols/config: pointer ladder `uint32_t*`, `uint32_t**`, `uint32_t***`; `int64_t*` then pointer-to-pointer via `ReferentType: 4097`; forward-ref `struct OnlyInMerge1` with `HasUniqueName`; `LF_ARGLIST` and `LF_PROCEDURE` over the `uint32_t` chain.
- Dependencies/integration: consumed with `merge-types-2.yaml` to validate canonical type merging across reordered indices.
- Risks/study notes: procedure declares `ParameterCount: 0` while its arglist has three entries, so the fixture may intentionally probe tolerance to inconsistent metadata.
