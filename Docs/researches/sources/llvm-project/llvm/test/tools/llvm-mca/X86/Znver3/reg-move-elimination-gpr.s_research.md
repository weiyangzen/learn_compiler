# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/reg-move-elimination-gpr.s

Source group: `group-007165-ae88be2d940b`
Grouped report: `Docs/researches/groups/group-007165-ae88be2d940b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/reg-move-elimination-gpr.s`
- Purpose: regression test that `llvm-mca` models Zen 3 integer register move elimination for GPR-to-GPR `mov` and `xchg`, in both 32-bit and 64-bit forms.
- Important configuration: `RUN` uses `llvm-mca -mcpu=znver3 -iterations=1000 -timeline -register-file-stats`; four `LLVM-MCA-BEGIN/END` regions isolate `movl`, `movq`, `xchgl`, and `xchgq` chains.
- Key expectations: plain `mov` is modeled as `1` uOp, latency `0`, throughput `0.17`, with `Zn3IntegerPRF` reporting `14000` optimizable moves and `14000` eliminated; `xchg` is modeled as `2` uOps, throughput `0.33`, yet still reports `28000` optimizable/eliminated moves, implying llvm-mca decomposes swaps into eliminable rename moves.
- Integration role: validates the Znver3 scheduler/register-file model plus generated `FileCheck` output shape, including zero register mappings and zero resource pressure for these rename-only cases.
- Risks/study notes: very brittle to timeline formatting and machine-model tuning; the `FIXME` about `MOVSX32rr32` shows this file is intentionally incomplete for related sign-extension move cases.
