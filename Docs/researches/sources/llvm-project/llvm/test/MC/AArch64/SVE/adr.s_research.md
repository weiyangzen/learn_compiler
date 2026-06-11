# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/adr.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/adr.s`
Positive coverage for SVE `adr` with `.s` and `.d`, including defaulted shifts and explicit `lsl/uxtw/sxtw` variants. The exact encodings make this a useful mini-spec for how shift kind and amount occupy opcode bits in vector address generation.
