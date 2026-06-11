# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/literal-arm.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/literal-arm.s`
Purpose: checks annotation of PC-relative ARM literal loads/prefetches/co-processor loads with computed target comments. Important instructions span AddrMode_i12, AddrMode3, AddrMode5, plus non-PC-relative counterexamples that must not be annotated; symbols `foo`, `_start`, `bar` anchor target addresses. Integration role is operand post-processing in objdump rather than raw decoding; risk is off-by-PC-bias math and alignment-sensitive comment generation.
