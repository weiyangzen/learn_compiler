# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/zero-idioms.s

Source group: `group-007158-7cfb4bc1d26b`
Grouped report: `Docs/researches/groups/group-007158-7cfb4bc1d26b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/zero-idioms.s`
- Purpose: validates zero-idiom handling on Zen 1 with `llvm-mca -timeline -register-file-stats -iterations=1`. It is not just a throughput test; it also checks register-file behavior.
- Important content: the file covers scalar integer zeroing (`sub reg,reg`, `xor reg,reg`), MMX/SSE/AVX compare-greater-than self-comparisons, subtract-self idioms, `andn/pandn` self-forms, and `xor/pxor/vxor/vpxor` self-forms. It includes same-register destinations and separate-destination vector forms (`... -> %xmm5/%ymm5`) to show zero-result detection is not limited to destructive writes. One invalid MMX form is intentionally commented out.
- Dependencies/configuration: besides normal instruction tables, this test depends on timeline rendering, average wait-time reporting, resource pressure accounting, and two physical register files: `ZnFpuPRF` and `ZnIntegerPRF`.
- Integration role: this is a regression test for zero-idiom recognition in the scheduler/register-file model. The key checked outcome is `Total number of mappings created: 0` and max mappings `0` for both PRFs, even though the instructions still have nonzero uOps and resource pressure entries.
- Risks/study notes: the subtle point is that “zero idiom” here is about dependency/register-file treatment, not “free instruction” elimination. The timeline and pressure tables still matter, but the PRF stats are the real assertion. This file is also useful for seeing how vector width changes uOps/resource pressure while preserving the zero-mapping property.
