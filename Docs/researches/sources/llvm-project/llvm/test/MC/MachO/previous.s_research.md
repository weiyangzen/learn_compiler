# Research: sources/llvm-project/llvm/test/MC/MachO/previous.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/previous.s`
Purpose: parser/pretty-printer test for `.previous` section stack behavior. It switches `.text -> .data -> previous -> previous` and checks that the active section toggles back correctly. Study note: this is assembler state-machine coverage.
