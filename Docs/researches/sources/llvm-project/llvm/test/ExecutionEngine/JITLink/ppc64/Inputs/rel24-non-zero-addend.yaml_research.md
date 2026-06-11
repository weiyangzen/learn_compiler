# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/Inputs/rel24-non-zero-addend.yaml

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/Inputs/rel24-non-zero-addend.yaml`
Purpose: synthetic ELF fixture for PPC64 `REL24` and related relocations with non-zero addends, plus `.eh_frame` references. Important configuration is the explicit relocation tables in `.rela.text`, `.rela.text.startup`, `.rela.toc`, and `.rela.eh_frame`; integration is via YAML-based object construction for corner cases normal assembly would not isolate cleanly.
