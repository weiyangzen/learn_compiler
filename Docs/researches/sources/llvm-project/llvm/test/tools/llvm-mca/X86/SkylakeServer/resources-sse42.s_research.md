# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-sse42.s

Source group: `group-007154-a144bd00c9c5`
Grouped report: `Docs/researches/groups/group-007154-a144bd00c9c5_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-sse42.s`

- Purpose: focused `llvm-mca` coverage for SSE4.2-specific instructions on Skylake Server, especially `crc32*`, packed-string compare instructions (`pcmpestri/m`, `pcmpistri/m`), and `pcmpgtq`.
- Important visible configuration: same `RUN` pattern as other SKX tests, with explicit register and memory forms. The checks show a clear split between cheap scalar CRC instructions and much more expensive text-comparison instructions, with `pcmpestr*` at very high uOp counts and throughput `4.00`.
- Dependencies/integration role: validates the X86 scheduling model for instructions that are easy to mis-model because they mix scalar integer behavior, vector operands, and implicit string/flag semantics. It also verifies per-port pressure accounting, not just latency totals.
- Risks/study notes: the packed-string compare instructions are the main sensitivity point; they have unusually large modeled costs, so any scheduling-model change will be obvious here. Memory forms consistently add load pressure, while `crc32*` stays simple and Port1-centric in the checked output.
