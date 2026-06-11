# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/DXContainer/dump-section.yaml

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/DXContainer/dump-section.yaml`
Purpose: tests `--dump-section` on DXContainer `DXIL` and `PSV0` parts. Important symbols/configuration: dumped `DXIL` must disassemble as valid LLVM bitcode and have expected byte size; dumped `PSV0` size and raw bytes are checked with `od`. Dependencies/integration: validates special handling for DXIL payload extraction and opaque raw extraction for other parts. Risks/study notes: the `PSV0` comments effectively document the binary layout contract for compute-shader PSV info.
