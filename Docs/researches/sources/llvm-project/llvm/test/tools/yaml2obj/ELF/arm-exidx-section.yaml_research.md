# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/arm-exidx-section.yaml

Source group: `group-007193-ef58c52c93a6`
Grouped report: `Docs/researches/groups/group-007193-ef58c52c93a6_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/arm-exidx-section.yaml`
- Purpose and integration: tests custom handling of `SHT_ARM_EXIDX` sections, including encoded entry serialization for little/big-endian and 32/64-bit objects, special symbolic value `EXIDX_CANTUNWIND`, generic section-property overrides, and validation of allowed `Entries`/`Content`/`Size` combinations.
- Important symbols, risks, study notes: important dependencies are ELF `Machine: EM_ARM`, section `Entries` with `Offset` and `Value`, and error cases showing that `SHT_ARM_EXIDX` is only recognized for ARM targets; this file also documents the generic content-sizing rule and the mutual exclusion of structured `Entries` with raw `Content` or `Size`.
