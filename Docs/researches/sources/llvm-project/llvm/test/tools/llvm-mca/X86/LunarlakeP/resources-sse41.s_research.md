# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-sse41.s

Source group: `group-007128-a8d043076658`
Grouped report: `Docs/researches/groups/group-007128-a8d043076658_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-sse41.s`
- Purpose: tests SSE4.1 blends, dot products, extract/insert, sign/zero extension moves, min/max, `ptest`, rounding, and other late-SSE integer/vector ops.
- Important config/symbols: uses many immediate-controlled ops (`blend*`, `dpp*`, `round*`, `mpsadbw`, `pextr*`, `pinsr*`); `movntdqa` is modeled as a load.
- Dependencies: `llvm-mca` Lunarlake model plus generated `FileCheck` checks.
- Integration role: covers the richer SSE4.1 semantics that often have backend-specific decompositions, especially extraction/insertion and packed widening moves.
- Risks: several instructions have nontrivial canonicalization in checks (`blendv*`, `pblendvb` show explicit mask operand duplication); if instruction printing changes, golden text changes even without scheduler changes.
- Study notes: simple blends are cheap, but `dpps`, `round*`, and some extract/store forms are materially heavier; sign/zero-extension moves are uniformly modeled as low-cost register ops plus a load penalty for memory forms.
