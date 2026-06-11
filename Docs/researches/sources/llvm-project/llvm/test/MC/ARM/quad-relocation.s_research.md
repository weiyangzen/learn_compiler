# Research: sources/llvm-project/llvm/test/MC/ARM/quad-relocation.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/quad-relocation.s`
Negative object-emission test showing `.quad(symbol)` and `.8byte symbol` are unsupported relocation forms on ARM and ARM Darwin. The only important symbol is `symbol:` aligned to 8 bytes before those directives. It protects against accidental acceptance of 64-bit relocations in a 32-bit ARM object pipeline.
