# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Olympus/flag-manipulation-instructions.s

Source group: `group-007056-060da90a8ddf`
Grouped report: `Docs/researches/groups/group-007056-060da90a8ddf_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Olympus/flag-manipulation-instructions.s`
This file is a compact `llvm-mca` instruction-table test for Olympus flag-manipulation instructions. The `RUN` line uses `-instruction-tables`, so the file checks per-instruction modeling rather than timeline behavior.

Important symbols/instructions:
- `setf8`, `setf16`
- `rmif`
- `cfinv`
- `axflag`
- `xaflag`

What the checks assert:
- Every listed instruction is `1` uOp, latency `1`, reciprocal throughput `0.17`.
- All are marked with `HasSideEffects (U)`, which matches their architectural role around flags/state.
- Resource pressure is evenly spread across `OlympusUnitF*` and `OlympusUnitS*`, with identical per-instruction resource signatures.

Dependencies and integration role:
- Depends on `llvm-mca`’s Olympus scheduling model and `FileCheck`.
- Serves as a narrow backend contract for uncommon flag-state instructions that are easy to miss in scheduler tables.

Risks and study notes:
- Because all six instructions share an identical model, this test will not distinguish subtle per-op differences if the backend later needs them.
- Its strength is coverage of rare instructions with side effects; its weakness is low diagnostic specificity when one instruction changes.
