# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-vpclmulqdq.s

Source group: `group-007128-a8d043076658`
Grouped report: `Docs/researches/groups/group-007128-a8d043076658_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-vpclmulqdq.s`
- Purpose: validates YMM `vpclmulqdq` scheduling on Lunarlake.
- Important config/symbols: only immediate `$11` is tested; register form is 1 uOp, 3-cycle latency, `0.50` throughput; memory form is 2 uOps and `2.33` throughput.
- Dependencies: same `llvm-mca`/`FileCheck` setup as adjacent Lunarlake resource tests.
- Integration role: AVX/VEX counterpart to the legacy `pclmulqdq` test, ensuring vectorized carry-less multiply gets its own model checks.
- Risks: narrow coverage leaves lane-width and immediate-pattern differences untested.
- Study notes: register form uses vector ports 02/03; memory form adds standard load pressure on ports 20/21/22 and also keeps some compute pressure on 02/03.
