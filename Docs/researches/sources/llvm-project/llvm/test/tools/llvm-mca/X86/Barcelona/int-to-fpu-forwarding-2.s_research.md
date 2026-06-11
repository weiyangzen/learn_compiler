# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/int-to-fpu-forwarding-2.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/int-to-fpu-forwarding-2.s`
This file contrasts true int-to-FP conversions (`cvtsi2ss`, `cvtsi2sd`) with raw bit moves (`movd`, `movq`) into XMM. Integration role is to lock in the higher uOp count and latency of conversion paths versus the cheap 1-uOp move paths; study note: use it as the baseline cost table for integer-to-XMM transfer styles.
