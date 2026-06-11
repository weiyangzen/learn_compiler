# Research: sources/llvm-project/llvm/test/MC/X86/movabs-large.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/movabs-large.s`
Purpose: tests when large absolute moffset operands force `mov` to canonicalize to `movabs`, and when smaller/sign-extended values stay as normal memory forms. Important configuration is `x86_64 --show-encoding`; visible cut points are `0x1234567890`, `0x12345678`, `0x7fffffff`, `0x80000000`, and `0xffffffff80000000`. Integration role: this is a selector test for address-size semantics and sign extension; risk is emitting the wrong opcode family or mishandling 32-to-64 address interpretation.
