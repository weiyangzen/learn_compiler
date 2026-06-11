# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/partial-reg-update-6.s

Source group: `group-007163-018431068e97`
Grouped report: `Docs/researches/groups/group-007163-018431068e97_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/partial-reg-update-6.s`
- Purpose: tests partial-register false dependencies for memory-form `lzcntw` while separating load start from execute readiness.
- Important symbols/configuration: `imull %edx,%ecx`, then two folded-load `lzcntw` writes to `%cx`; `-iterations=1500`, `-timeline-max-iterations=4`.
- Dependencies: Znver3 integer scheduling, folded-load modeling, AGU/LSU/load resource accounting, and partial-register rename semantics.
- Integration role: checks the first `lzcntw` waits on `%ecx` because of the preceding `imul`, the second waits on `%cx`, but both folded loads can begin immediately and consume memory resources before the false dependency clears.
- Risks: backend changes could accidentally tie load start to destination readiness, producing correct dependencies but wrong resource pressure and timeline shape.
- Study notes: this file is valuable because the expected resource pressure includes both ALU-side and load-side usage for the `lzcntw` instructions, making it more diagnostic than the register-only partial-register tests.
