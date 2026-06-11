# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/flag-manipulation-instructions.s

Source group: `group-007032-d82ae04ebd5e`
Grouped report: `Docs/researches/groups/group-007032-d82ae04ebd5e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/flag-manipulation-instructions.s`
This is a very small feature probe for flag-manipulation instructions: `setf8`, `setf16`, `rmif`, `cfinv`, `axflag`, and `xaflag`. It targets uncommon NZCV/FP-flag control paths rather than throughput breadth. Its usefulness is high for gating parser support, but the file is too small to say anything about variant completeness or performance modeling depth.
