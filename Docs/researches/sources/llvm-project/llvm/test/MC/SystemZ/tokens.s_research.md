# Research: sources/llvm-project/llvm/test/MC/SystemZ/tokens.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/tokens.s`
Negative lexical/syntactic coverage for invalid instruction plus malformed address/register tokens: broken parens, illegal address-register classes, high vector regs in wrong contexts, bad `%` forms, and malformed indexed operands. It depends on the target tokenizer/address parser and diagnostic text; role is protecting parser rejection paths. Study note: because all mnemonics are fake (`foo`), many diagnostics exercise generic token parsing before instruction selection.
