# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-sse3.s

Source group: `group-007128-a8d043076658`
Grouped report: `Docs/researches/groups/group-007128-a8d043076658_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-sse3.s`
- Purpose: validates SSE3-specific instructions: alternating add/sub, horizontal add/sub, `lddqu`, duplication moves, and `monitor`/`mwait`.
- Important config/symbols: `monitor` and `mwait` are marked side-effecting with latency `100`; `lddqu` is a load-only case; duplicate moves (`movddup`, `movshdup`, `movsldup`) have separate reg/mem forms.
- Dependencies: same Lunarlake `llvm-mca` harness.
- Integration role: isolates SSE3 behaviors that are not present in SSE1/SSE2, especially horizontal ops and power-management instructions.
- Risks: `monitor`/`mwait` are architecture-sensitive and often approximated; horizontal ops have multi-uOp decompositions that can change with tuning.
- Study notes: horizontal ops consume more uOps and vector-port pressure than simple arithmetic; duplication moves are cheap in register form but expensive as loads.
