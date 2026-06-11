# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-lea.s

Source group: `group-007130-ebd0ba8761c6`
Grouped report: `Docs/researches/groups/group-007130-ebd0ba8761c6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-lea.s`
- Purpose: dense matrix test for `lea` on SLM across width, base/index size, scale, and displacement patterns.
- Important configuration: every case is emitted three times for `%cx/%ecx/%rcx`, and repeated for no displacement, `-16`, and `1024`; all use `-instruction-tables`.
- Important symbols/data: every checked form canonicalizes to a single-uop, latency-1, throughput-1.00 instruction, all using only `SLM_IEC_RSV1`.
- Dependencies: assembler canonicalization of AT&T `lea` spellings and `llvm-mca` address-generation classification for SLM.
- Integration role: ensures SLM does not differentiate “simple” vs “complex” LEAs in the model, even across operand-size and addressing-form variations visible here.
- Risks/study notes: this is largely a canonicalization and uniformity test. If output spellings change (`lea 0(), %cx` -> `leaw 0, %cx`) many lines fail even if the underlying cost is unchanged.
