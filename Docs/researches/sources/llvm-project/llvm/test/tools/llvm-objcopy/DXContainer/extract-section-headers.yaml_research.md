# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/DXContainer/extract-section-headers.yaml

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/DXContainer/extract-section-headers.yaml`
Purpose: tests extracting arbitrary fake DXContainer parts into separate single-part containers. Important symbols/configuration: extracts `FKE1` and `FKE4`, then checks resulting header sizes and `PartOffsets=[36]`. Dependencies/integration: verifies generic-part support, not just named shader-related parts. Risks/study notes: useful to confirm unknown parts are first-class citizens in extraction logic.
