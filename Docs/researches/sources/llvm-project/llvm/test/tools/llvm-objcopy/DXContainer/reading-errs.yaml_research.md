# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/DXContainer/reading-errs.yaml

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/DXContainer/reading-errs.yaml`
Purpose: negative reader tests for invalid DXContainer inputs. Important symbols/configuration: one document has duplicate `DXIL` parts; another has first part offset outside file bounds. Dependencies/integration: reader validation before transformation/copy. Risks/study notes: duplicate-`DXIL` prohibition is a semantic rule, while out-of-bounds is structural integrity checking.
