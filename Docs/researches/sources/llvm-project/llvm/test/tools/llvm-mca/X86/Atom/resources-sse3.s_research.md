# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Atom/resources-sse3.s

Source group: `group-007086-589ef5f18ed2`
Grouped report: `Docs/researches/groups/group-007086-589ef5f18ed2_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Atom/resources-sse3.s`
- Purpose: focused SSE3 regression for `addsub*`, horizontal add/sub, `lddqu`, duplicate-move instructions, and the special instructions `monitor`/`mwait`.
- Important symbols/data: `addsubpd` is modeled like heavier packed-double FP (`3` uops, latency `6`), while `addsubps` stays lightweight; `hadd*`/`hsub*` are notably more expensive than simple adds.
- Side-effect notes: `monitor` and `mwait` are marked `U` and have very high latency/throughput (`45/22.50` and `46/23.00`), which makes them clearly distinct from ordinary SIMD ops.
- Integration role: fills the SSE3 gap in Atom instruction-table coverage and checks that `lddqu` has separate load behavior from regular aligned/unaligned moves.
- Risks/study notes: small and targeted, but it is limited to scheduler characteristics; no semantic distinction around power-management or memory-ordering behavior is exercised beyond the metadata.
