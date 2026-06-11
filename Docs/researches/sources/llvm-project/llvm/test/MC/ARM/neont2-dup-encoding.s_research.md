# Research: sources/llvm-project/llvm/test/MC/ARM/neont2-dup-encoding.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neont2-dup-encoding.s`
Thumb-2 NEON duplication test for `vdup` from ARM core registers and from lanes of `d` registers into both `d` and `q` destinations. Important symbols are lane indices, element widths, and the two source classes (GPR vs vector lane). This is useful for studying register/lane field packing, with moderate risk because lane index bits are easy to mis-encode.
