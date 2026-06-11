# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/DXContainer/copy-basic.yaml

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/DXContainer/copy-basic.yaml`
Purpose: golden copy test ensuring `llvm-objcopy` preserves an entire DXContainer byte-for-byte. Important symbols/configuration: realistic compute-shader container with `DXIL`, `SFI0`, `HASH`, `ISG1`, `OSG1`, `RTS0`, `PSV0`. Dependencies/integration: `yaml2obj` creates the input, `cmp` verifies exact output identity. Risks/study notes: this is a broad structural sanity test for DXContainer reader/writer symmetry.
