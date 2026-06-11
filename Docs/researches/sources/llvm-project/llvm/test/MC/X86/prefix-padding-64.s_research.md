# Research: sources/llvm-project/llvm/test/MC/X86/prefix-padding-64.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/prefix-padding-64.s`
Purpose: 64-bit version of prefix-padding coverage, including section switching and later `foo` symbol placement. Important config: `-mcpu=skylake`, `andq $foo, ...`, and distinct checks for `%rcx/%rsp/%rbp` plus segment overrides. Integration role: same alignment-padder validation in x86_64, where REX and address-size rules differ; risk is illegal prefix stacks or miscomputed align padding in non-default sections.
