# Research: sources/llvm-project/llvm/test/MC/X86/movrs-avx10-att-64.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/movrs-avx10-att-64.s`
Purpose: tests AVX10 vector `vmovrs{b,d,q,w}` encodings in AT&T syntax for `zmm` destinations, masking, zeroing, and EVEX compressed-disp boundaries. Important symbols/config: `%zmm22`, `%k7`, `{z}`, and displacement limits `8128/-8192` or `-2048` with indexed addressing. Integration role: exercises EVEX tuple/displacement rules and mask decoration printing; risk is bad EVEX bits or incorrect disp8 scaling.
