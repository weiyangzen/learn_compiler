# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/int-to-fpu-forwarding-1.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/int-to-fpu-forwarding-1.s`
Four code regions cover `pinsrb/w/d/q` into `xmm0`, each repeated with two immediate lane indices to check stable throughput and resource use across element sizes. The model treats all these inserts as 2-uOp, 2-cycle operations using SBPort1 and SBPort5; risk: the immediates are coverage only, not separate performance cases.
