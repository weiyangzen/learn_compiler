# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/rel-rela-section.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/rel-rela-section.yaml`
Purpose: generic `SHT_REL`/`SHT_RELA` emission test showing minimal output for default cases and hard-failure on invalid entry sizes. Important configuration is `.rela.dyn` and `.rel.dyn` with implicit `sh_info == 0`; risk is broken default-field suppression or accepting malformed relocation tables.
