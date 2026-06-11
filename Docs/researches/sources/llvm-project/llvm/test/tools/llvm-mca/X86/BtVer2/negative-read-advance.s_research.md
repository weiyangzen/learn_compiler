# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/negative-read-advance.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/negative-read-advance.s`
One `add %ebx, %ebx` feeds five `vpinsrd` operations with different immediates and destination registers. This is a negative/regression case for read-advance heuristics: the inserts do not all become instantly ready, and later ones still accrue queue wait, which guards against overly aggressive operand-read modeling.
