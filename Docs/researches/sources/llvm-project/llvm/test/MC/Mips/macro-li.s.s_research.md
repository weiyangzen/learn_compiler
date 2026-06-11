# Research: sources/llvm-project/llvm/test/MC/Mips/macro-li.s.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-li.s.s`
- Purpose: tests `li.s` for single-precision constants into GPRs and FPRs across ABIs and PIC modes.
- Key config: O32/N32/N64 with and without `-position-independent`.
- Important symbols: direct bit-pattern materialization with `lui/ori`, literal pools in `.rodata` with `.4byte`, `%got`/`%hi`/`%highest` relocation paths, `lwc1`, `mtc1`.
- Integration role: single-precision analogue of `li.d`, but many common constants fit directly into 32 bits and avoid literal pools for GPR destinations.
- Risks/study notes: GPR `li.s` is pure integer bit-pattern synthesis; FPR `li.s` uses memory load for most nontrivial values rather than synthesize-and-move.
