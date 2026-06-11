# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/partially-overlapping-groups.s

Source group: `group-007081-7bc3f879c44e`
Grouped report: `Docs/researches/groups/group-007081-7bc3f879c44e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/partially-overlapping-groups.s`
- Purpose: regression test for crash avoidance with partially overlapping resource groups on Alder Lake P.
- Important symbols/config: marked with `# Issue #57548`; runs `llvm-mca` in summary-only mode with three AVX instructions.
- Dependencies: Alder Lake resource-group modeling and summary-view output.
- Integration role: protects simulator stability when instructions consume overlapping groups, not just raw performance numbers.
- Risks: very narrow behavioral coverage; it proves “does not crash” plus a few top-level stats, but not detailed resource attribution.
- Study notes: the chosen sequence (`vpsllw`, `vpsllw`, `vpand`) yields sane summary numbers (`503` cycles, `500` uOps, `1.0` block throughput), which is enough to show the overlap case is handled.
