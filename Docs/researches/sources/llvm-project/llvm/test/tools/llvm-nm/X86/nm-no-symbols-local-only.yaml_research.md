# Research: sources/llvm-project/llvm/test/tools/llvm-nm/X86/nm-no-symbols-local-only.yaml

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-nm/X86/nm-no-symbols-local-only.yaml`
Purpose: tests that `llvm-nm` prints nothing, not a “no symbols” error, when an object contains only local symbols. Important symbols/configuration: YAML-generated ELF relocatable with one `STT_FILE` local symbol `foo.c`; `count 0` enforces empty output. Dependencies/integration: depends on `yaml2obj` and `llvm-nm` symbol-filtering behavior. Risks/study notes: subtle UI/diagnostic policy test rather than format parsing.
