# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/vsetivli-lmul-sew-instrument.s

Source group: `group-007078-ab26bed3e78e`
Grouped report: `Docs/researches/groups/group-007078-ab26bed3e78e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/vsetivli-lmul-sew-instrument.s`
- Purpose: another vtype-state regression, this time using a very expensive op (`vdiv.vv`) so `SEW`/`LMUL` effects are unmistakable.
- Important symbols/configuration: `-timeline -iterations=1`; compares `vsetivli ... e8, m1` + `vdiv.vv` against `vsetivli ... e32, m8` + `vdiv.vv`.
- Visible dependency surface: same X280 vector resources; only the divide instruction dominates runtime.
- Integration role: checks that `vdiv.vv` is modeled at `128` latency / throughput for `e8,m1` and `1024` for `e32,m8`. The file is essentially a proof that `llvm-mca` selects the right schedule variant from the active `vtype`.
- Risks: long-latency ops make totals huge and the timeline gets truncated, so minor scheduler changes produce obvious diff noise.
- Study notes: the truncated timeline is expected here and is part of the signal; the useful data is in the instruction table and resource pressure, not the full visual timeline.
