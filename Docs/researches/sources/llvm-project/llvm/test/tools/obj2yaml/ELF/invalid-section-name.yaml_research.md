# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/invalid-section-name.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/invalid-section-name.yaml`
Purpose: regression test against crashes/asserts when section names contain non-representable bytes in `.shstrtab`. Important behavior is graceful YAML emission with some escaped/quoted `Name` instead of termination; risk is unsafe character handling in section-name printing.
