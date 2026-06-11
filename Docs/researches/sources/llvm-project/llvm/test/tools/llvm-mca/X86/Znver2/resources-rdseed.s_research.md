# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-rdseed.s

Source group: `group-007160-442d9c49c642`
Grouped report: `Docs/researches/groups/group-007160-442d9c49c642_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-rdseed.s`
- Purpose: parallel to `rdrand.s`, but for `rdseed`.
- Important symbols/config: covers `rdseedw/l/q`, all marked side-effecting.
- Dependencies/integration: protects backend support for hardware seed-generation instructions in the Znver2 model.
- Notable visible behavior: identical visible profile to `rdrand`: `1` uOp, latency `100`, throughput `0.25`, no resource pressure.
- Risks/study notes: another metadata-presence test more than a trustworthy timing benchmark.
