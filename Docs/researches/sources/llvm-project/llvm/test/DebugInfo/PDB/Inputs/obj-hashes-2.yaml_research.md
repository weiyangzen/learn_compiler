# Research: sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/obj-hashes-2.yaml

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/obj-hashes-2.yaml`
- Purpose: second COFF object hash fixture with extra type noise and reordered `.debug$T` records.
- Important symbols/config: adds `double**`, reorders `int**`, `int***`, `char**`; still uses the same static section symbol checksum and length as file 1.
- Dependencies/integration: paired with `obj-hashes-1.yaml` to verify hashing/canonicalization ignores inconsequential record order differences.
- Risks/study notes: identical section checksum despite different visible type ordering suggests the test is about downstream computed hashes, not raw file-diff equivalence.
