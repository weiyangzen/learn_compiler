# Research: sources/llvm-project/llvm/test/MC/M68k/operand.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/M68k/operand.s`
Parser test using `-show-inst-operands` to confirm `move.l #123, %d0` is tokenized as mnemonic, immediate, and register operand. It targets operand parsing internals rather than encoding.
