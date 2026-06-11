# Research: sources/llvm-project/llvm/test/MC/ARM/arm-elf-symver.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/arm-elf-symver.s`
- Purpose/config: ELF `.symver` regression covering defined/undefined symbols, `@`, `@@`, and `@@@` forms, plus relocations and symbol table results.
- Key coverage/integration/risk: checks how aliased names like `bar1@zed`, `bar3@@zed`, `bar5@@zed`, and `g1@@zed` materialize and how relocations target section symbols vs undefined versioned symbols; this is linker/ABI-facing symbol-version behavior.
