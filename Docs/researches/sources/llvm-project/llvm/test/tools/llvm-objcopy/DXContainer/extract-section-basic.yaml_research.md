# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/DXContainer/extract-section-basic.yaml

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/DXContainer/extract-section-basic.yaml`
Purpose: tests `--extract-section` creating a standalone DXContainer containing only `RTS0`. Important symbols/configuration: resulting container must have recomputed `FileSize`, `PartCount=1`, `PartOffsets=[36]`, and preserved root-signature payload. Dependencies/integration: validates DXContainer rewriting, not mere raw-part dumping. Risks/study notes: useful distinction from `--dump-section`: extraction wraps the part back into a legal DXContainer.
