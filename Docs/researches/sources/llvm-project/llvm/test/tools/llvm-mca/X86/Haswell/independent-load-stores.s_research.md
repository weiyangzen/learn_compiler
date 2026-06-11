# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/independent-load-stores.s

Source group: `group-007112-e31957bf56f0`
Grouped report: `Docs/researches/groups/group-007112-e31957bf56f0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/independent-load-stores.s`
- Purpose: alias-analysis sensitivity test for independent memory RMW operations on Haswell.
- Important configuration: two RUN lines differ only in alias handling: default / `-noalias=false`. `FileCheck` uses `ALL`, `NOALIAS`, and `YESALIAS` prefixes to compare both modes against one source.
- Important symbols/patterns: ten `addq $44, offset(%r14)` instructions at distinct offsets; same instruction table/resource pressure in both modes, but very different total cycles and timelines.
- Dependencies/integration: tests `llvm-mca`’s memory-dependence model, not parsing or scheduling metadata. It verifies that alias pessimism serializes the block while no-alias mode allows overlap.
- Risks: easy to misunderstand because the instruction metadata does not change; only the dynamic timeline/wait behavior changes. The test would fail if default alias assumptions or `-noalias=false` semantics change.
- Study notes: this is a clean study case for separating static scheduling data from runtime dependence assumptions. In the checked output, `NOALIAS` keeps per-op wait near 1 cycle, while `YESALIAS` builds a long serialized queue.
