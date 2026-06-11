# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-sse3.s

Source group: `group-007157-8bc8030e91c7`
Grouped report: `Docs/researches/groups/group-007157-8bc8030e91c7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-sse3.s`
- Purpose: Znver1 resource test for the smaller SSE3 set: add/sub pair ops, horizontal add/sub ops, `lddqu`, duplication moves, and the privileged/side-effectful `monitor`/`mwait`.
- Important configuration: same `x86_64`/`znver1` `llvm-mca` instruction-table run; checks include the standard instruction info block plus resource pressure totals.
- Notable visible behavior: `hadd*`/`hsub*` have noticeably higher latency and zero-attributed resource rows in the pressure table, while simple dup moves (`movddup`, `movshdup`, `movsldup`) behave like lightweight shuffle-class instructions; `monitor` and `mwait` are flagged `U`, with `mwait` also marked load+store.
- Dependencies/integration role: targets the Znver1 model’s treatment of SSE3-specific shuffle/horizontal instructions that do not look like plain adds or moves, plus architectural monitoring instructions.
- Risks/study notes: blank pressure rows for `hadd*`/`hsub*`/`monitor`/`mwait` make this file good for spotting “special modeled” instructions; `lddqu` is only present as a memory form, so this file mainly validates load-path handling for that opcode.
