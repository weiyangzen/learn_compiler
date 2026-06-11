# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/int-to-fpu-forwarding-1.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/int-to-fpu-forwarding-1.s`
Four isolated regions cover `vpinsrb`, `vpinsrw`, `vpinsrd`, and `vpinsrq` chains inserting integer values into XMM registers. All are expected to be 2-uOp, 7-latency operations with 1.00 IPC, so the file anchors BtVer2 integer-to-vector forwarding costs across element sizes.
