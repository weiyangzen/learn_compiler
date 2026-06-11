# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/DXContainer/remove-headers.yaml

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/DXContainer/remove-headers.yaml`
Purpose: tests removing arbitrary DXContainer parts with `--remove-section`. Important symbols/configuration: removes `FKE1` and `FKE4`, checks new `FileSize`, `PartCount=5`, and compacted offsets. Dependencies/integration: part-filtering rewrite path. Risks/study notes: same arithmetic style as keep/extract tests; ensures removed parts vanish from both data area and header tables.
