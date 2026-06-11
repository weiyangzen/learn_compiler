# Research: sources/llvm-project/llvm/test/MC/Xtensa/Core/call-jump.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/Core/call-jump.s`
This test covers Xtensa call/jump forms: direct `call0`/`j`, indirect `callx0`/`jx`, and alias `ret`. It focuses on `CALL` vs `CALLX` instruction formats and the fact that branch targets are label-based fixups while indirect control flow is pure register encoding. Integration role: core control-transfer encoding. Study note: this is the smallest file to consult for Xtensa call/jump instruction families.
