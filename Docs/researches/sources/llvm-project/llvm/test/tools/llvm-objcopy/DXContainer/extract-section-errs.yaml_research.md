# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/DXContainer/extract-section-errs.yaml

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/DXContainer/extract-section-errs.yaml`
Purpose: negative tests for `--extract-section` on DXContainer. Important symbols/configuration: missing part name and bad `section=file` syntax. Dependencies/integration: command-line parsing plus DXContainer part lookup. Risks/study notes: syntax validation happens before file mutation.
