# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Premium-mte-instructions.s

Source group: `group-007024-b858f9a1f9d6`
Grouped report: `Docs/researches/groups/group-007024-b858f9a1f9d6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Premium-mte-instructions.s`
Purpose: instruction-table regression for Memory Tagging Extension instructions, mixing arithmetic/tag-generation ops with tagged loads/stores and writeback forms.

Important symbols/configuration: `RUN` reads `../Inputs/mte-instructions.s`. The checked set is broad: tag-generation/arithmetic (`irg`, `addg`, `subg`, `gmi`, `subp`, `subps`), single- and pair-granule stores (`stg`, `stzg`, `st2g`, `stz2g`, `stgp` with plain/pre/post-index forms), tag loads/stores (`ldg`, `ldgm`, `stgm`, `stzgm`). Many ops are marked `HasSideEffects (U)`; memory ops are marked `MayLoad`/`MayStore`; latencies vary from 1-cycle scalar/tag ops to 4-cycle loads. Throughput differs sharply: `addg`/`subg`/`gmi`/`subp` families often `0.13`, `subps` `0.25`, memory stores mostly `0.50`, loads `0.25`.

Dependencies/integration role: depends on llvm-mca, FileCheck, and the external MTE input corpus. This file is the schedule-model regression point for nonstandard AArch64 MTE semantics, including stack-pointer forms and writeback addressing, and it exercises many non-vector resources.

Risks/study notes: this is a large, high-maintenance table with repeated variants whose only change is addressing mode or `sp`/`xzr` usage. It is easy for backend changes in side-effect flags, memory classification, or resource mapping to cause wide breakage. Study it in two buckets: scalar tag arithmetic first, then memory-tag loads/stores, since the resource signatures differ clearly between ALU-heavy and LS-heavy instructions.
