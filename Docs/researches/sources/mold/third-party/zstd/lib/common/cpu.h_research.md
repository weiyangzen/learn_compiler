# Research: sources/mold/third-party/zstd/lib/common/cpu.h

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/lib/common/cpu.h`
- Purpose/role: x86 CPUID feature detection wrapper with compiler-specific inline assembly fallbacks and per-feature predicates such as `ZSTD_cpuid_bmi2()` and `ZSTD_cpuid_avx2()`. `ZSTD_cpuid_t` stores the relevant leaf/register values from CPUID leaves 1 and 7.
- Risks/study notes: this is only meaningful on x86-family targets; non-x86 builds return zeroed feature words. Clang/MSVC PIC and reserved-register quirks are handled explicitly, which matters when reasoning about runtime dispatch correctness.
