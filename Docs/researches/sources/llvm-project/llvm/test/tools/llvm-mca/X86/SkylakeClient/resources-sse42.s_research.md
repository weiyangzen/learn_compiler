# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-sse42.s

Source group: `group-007146-98ada44e7226`
Grouped report: `Docs/researches/groups/group-007146-98ada44e7226_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-sse42.s`
- Purpose: validates Skylake modeling for SSE4.2 CRC instructions, string/text compare instructions (`pcmpestr*`, `pcmpistr*`), and `pcmpgtq`.
- Important configuration: same `llvm-mca` invocation on `x86_64` Skylake with instruction tables and exact `FileCheck` sequencing.
- Important symbols/patterns: CRC32 variants are split by operand width and destination width (`%ecx` vs `%rcx`) but all share the same simple 1-uOp register form and 2-uOp memory form. The `pcmpestr*`/`pcmpistr*` family is intentionally modeled as multi-uOp, high-latency, low-throughput instructions, with `pcmpestrm` the heaviest in the file.
- Dependencies: depends on X86 CRC and text-processing instruction definitions, alias printing, and Skylake scheduling/resource descriptions. The string-compare instructions especially rely on stable backend modeling because they spread work across several ports.
- Integration role: covers a narrow but specialized SSE4.2 subset that would be missed by generic SIMD tests; it checks that LLVM still models complex text-comparison instructions as expensive, nontrivial microcoded-ish sequences rather than ordinary SIMD compares.
- Risks and study notes: these instructions are good regression magnets because their hardware behavior is unusual and approximated. If the scheduler model changes, `pcmpestr*`/`pcmpistr*` numbers will likely drift first. `pcmpgtq` serves as the simple control case in contrast to the much heavier text-compare forms.
