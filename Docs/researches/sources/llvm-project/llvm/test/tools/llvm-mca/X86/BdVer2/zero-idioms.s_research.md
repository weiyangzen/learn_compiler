# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/zero-idioms.s

Source group: `group-007095-c2d6ab003854`
Grouped report: `Docs/researches/groups/group-007095-c2d6ab003854_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/zero-idioms.s`
- Purpose: broad zero-idiom recognition test across integer, MMX, SSE, and AVX compare/sub/andn/xor forms on BdVer2, with register-file stats enabled.
- Important configuration: `-timeline -register-file-stats -iterations=1`; checks zero latency/0.25 throughput for many idioms, with exceptions like `pcmpgtq` or saturated subtract families that still cost latency/resources.
- Important symbols/data: compares same-register destructive forms (`sub`, `xor`, `pcmpgt*`, `psub*`, `andn*`, `xor*`) and also VEX three-operand forms writing either the same register or a different destination. Register-file stats show only one floating-point mapping created, reinforcing that most zero idioms are dependency-breaking and rename-friendly.
- Dependencies/integration: this is the main BdVer2 test for zero-idiom optimization in `llvm-mca`, spanning instruction semantics, rename effects, latency, and timeline behavior.
- Risks/study notes: not every visually “self-op” is free here; `*q` compare variants and saturating/unsigned subtracts remain nonzero-cost. The file is valuable as a catalog of which idioms LLVM currently treats as zeroing on this target.
