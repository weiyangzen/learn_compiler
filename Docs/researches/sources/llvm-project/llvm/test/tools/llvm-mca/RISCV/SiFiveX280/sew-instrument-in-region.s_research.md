# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/sew-instrument-in-region.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/sew-instrument-in-region.s`
- Purpose: region-scoped happy-path SEW instrumentation test.
- Important symbols/config: region `foo` encloses `vsetvli e64,m1`, `LMUL M1`, `SEW E64`, then `vdiv.vv`; checks only region-local report.
- Dependencies/integration: combines region markers with RISCV-specific instrumentation.
- Risks/study notes: ensures region slicing does not strip or misorder adjacent instrumentation comments.
