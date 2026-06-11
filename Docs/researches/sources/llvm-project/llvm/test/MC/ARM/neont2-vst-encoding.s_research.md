# Research: sources/llvm-project/llvm/test/MC/ARM/neont2-vst-encoding.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neont2-vst-encoding.s`
Thumb-2 companion to the load test, covering `vst1`-`vst4`, lane stores, writeback, and one regression case tagged `rdar://11082188`. Important symbols are the same structured register-list forms and alignment qualifiers, but with store opcodes (`0x40/0xc0` leading bytes in checks). This integrates the Thumb structured-store encoder and highlights at least one historical bug around irregular register lists.
