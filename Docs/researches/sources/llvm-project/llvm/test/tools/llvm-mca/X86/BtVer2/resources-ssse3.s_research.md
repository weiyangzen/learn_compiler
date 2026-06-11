# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-ssse3.s

Source group: `group-007101-ac6aca6d756c`
Grouped report: `Docs/researches/groups/group-007101-ac6aca6d756c_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-ssse3.s`
- Purpose: regression suite for SSSE3 absolute value, align, horizontal add/sub, multiply-add, rounded multiply, byte shuffle, and sign instructions across MMX and XMM forms.
- Important configuration/symbols: many ops are 1 uOp and cheap; XMM horizontal ops cost slightly more than MMX forms; `pshufb` on XMM is notably heavier at 3 uOps/throughput 2.00, unlike the MMX form.
- Dependencies/integration: validates BtVer2 vector-integer execution and load folding across both MMX and XMM domains, with `JVIMUL` used for multiply-like instructions.
- Risks/study notes: the MMX/XMM parallel coverage is the key value here. `pshufb` is the standout complexity point, and the file is useful for spotting domain-specific schedule differences that would be lost in a single-width test.
