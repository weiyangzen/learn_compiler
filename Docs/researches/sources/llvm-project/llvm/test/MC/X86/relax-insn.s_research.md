# Research: sources/llvm-project/llvm/test/MC/X86/relax-insn.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/relax-insn.s`
Purpose: tiny relocation/relaxation sanity check that `pushw $foo` is preserved and assembled in an object context. Important symbol is global `foo`. Integration role: keeps push-immediate relocation handling from over-relaxing or misencoding; risk is changing instruction class during fixup.
