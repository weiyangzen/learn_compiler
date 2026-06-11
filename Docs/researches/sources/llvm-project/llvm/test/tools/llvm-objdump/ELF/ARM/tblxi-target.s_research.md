# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/tblxi-target.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/tblxi-target.s`
Purpose: verifies target address comments for Thumb `blx` immediate instructions when the instruction is not 32-bit aligned. Key symbols are ARM `foo`, Thumb `test`, and ARM `bar`, with alignment forced by `.p2align 2` only before `bar`. Integration role is branch-target reconstruction across ISA state changes; risk is miscomputed offsets when instruction address parity/alignment matters.
