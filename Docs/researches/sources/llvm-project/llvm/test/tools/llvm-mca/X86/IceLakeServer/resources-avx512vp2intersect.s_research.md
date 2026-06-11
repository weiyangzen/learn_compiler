# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512vp2intersect.s

Source group: `group-007122-a9ccea0bc6ed`
Grouped report: `Docs/researches/groups/group-007122-a9ccea0bc6ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512vp2intersect.s`
Purpose: regression for full-width `vp2intersectd/q` modeling. Important configuration: although stored under `IceLakeServer`, the `RUN` line uses `-mcpu=tigerlake`; it tests ZMM register, memory, and broadcast forms and expects 1 uOp/1-cycle/1.00 throughput for reg-reg, 2 uOps/8-cycle for memory. Dependencies/integration: ties together assembler support for VP2INTERSECT and the Tiger Lake scheduling tables exposed through `llvm-mca`. Risks/study notes: directory and `mcpu` mismatch is intentional in the source as shown, so future repo readers should not assume directory name equals CPU target; current checks also assert simple Port0 compute plus Port2/3 load pressure.
