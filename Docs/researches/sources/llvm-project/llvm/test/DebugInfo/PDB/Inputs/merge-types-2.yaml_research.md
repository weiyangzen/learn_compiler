# Research: sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/merge-types-2.yaml

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/merge-types-2.yaml`
- Purpose: second TPI merge input with reordered but equivalent `uint32_t` chain, plus unique `int64_t**` and unique forward decl.
- Important symbols/config: reordered `uint32_t*`/`**`/`***`, shared-shape arglist and procedure, separate `int64_t*` and `int64_t**`, forward-ref `OnlyInMerge2`.
- Dependencies/integration: paired with `merge-types-1.yaml` for order-insensitive structural deduplication.
- Risks/study notes: presence of `OnlyInMerge2` ensures nonshared unique names survive merge; same `ParameterCount: 0` vs populated arglist appears here too.
