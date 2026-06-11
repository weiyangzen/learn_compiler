# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/raddhnt.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/raddhnt.s`
Purpose: positive encode/decode coverage for `raddhnt` over the same legal width ladder as `raddhnb.s`. Integration role is opcode regression coverage for the top-half narrowing form. Study note: compare encodings with `raddhnb.s` to see how LLVM separates bottom/top forms.
