# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/DXContainer/only-section-headers.yaml

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/DXContainer/only-section-headers.yaml`
Purpose: tests `--only-section` retaining only selected DXContainer parts in-place. Important symbols/configuration: keeps `FKE1` and `FKE4`, checks recomputed `FileSize`, `PartCount=2`, and offsets `[40, 56]`. Dependencies/integration: validates part filtering and header compaction. Risks/study notes: comments show the exact file-size arithmetic expected from header rewriting.
