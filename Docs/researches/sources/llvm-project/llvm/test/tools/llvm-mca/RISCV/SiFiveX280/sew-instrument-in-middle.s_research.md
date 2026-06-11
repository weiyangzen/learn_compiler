# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/sew-instrument-in-middle.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/sew-instrument-in-middle.s`
- Purpose: verifies SEW can be overridden mid-stream and that missing SEW uses worst-case fallback.
- Important symbols/config: first `vdiv.vv` has no SEW instrument and checks worst-case `1024`; after `LMUL M8` + `SEW E64`, second `vdiv.vv` is also `1024`.
- Dependencies/integration: fallback policy plus explicit instrument state changes.
- Risks/study notes: comments explain intended semantics better than the numbers do; both instructions matching is deliberate, because worst-case on X280 is smallest SEW and `M8/E64` lands at the same cost here.
