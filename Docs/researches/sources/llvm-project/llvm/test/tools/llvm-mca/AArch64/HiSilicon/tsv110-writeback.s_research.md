# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/HiSilicon/tsv110-writeback.s

Source group: `group-007032-d82ae04ebd5e`
Grouped report: `Docs/researches/groups/group-007032-d82ae04ebd5e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/HiSilicon/tsv110-writeback.s`
This is a fully checked `llvm-mca` regression for AArch64 `-mcpu=tsv110`, focused on writeback-addressing behavior rather than ISA legality. The `RUN:` line fixes the target/config (`-mtriple=aarch64`, `--timeline`, `--timeline-max-iterations=1`, disabled instruction-info/resource-pressure), and `LLVM-MCA-BEGIN/END` regions `G01`-`G91` partition hundreds of load/store forms: SIMD structure loads/stores (`ld1`-`ld4`, `st1`-`st4`, `ld*r`), scalar/paired loads and stores, pre/post-indexed forms, and lane forms. The `CHECK:` blocks make this an executable microarchitecture spec: simple writeback loads/stores cluster around small fixed uOp/cycle counts, multi-register structure ops scale up, lane-indexed forms show large queue waits, and `G91` explicitly captures an address dependency chain (`ldr x2, [x1], #254` after `ldr x1, [x27], #254`). Main risk is brittleness: checks are auto-generated and enormous, so any TSV110 scheduling-model tweak or pretty-print change forces broad regeneration.
