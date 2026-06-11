# Research: sources/llvm-project/llvm/test/MC/X86/avx_vnni_int8-64-intel.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx_vnni_int8-64-intel.s`
Purpose: Intel-syntax 64-bit mirror for AVX-VNNI-INT8. Important symbols/config: same instruction set, explicit `xmmword ptr`/`ymmword ptr`, and `[rip]`, `[rbp + 8*r14 + ...]`, `[2*rbp - ...]` addressing. Integration role: verifies Intel operand ordering and memory-size spelling do not alter the expected encodings; risk/study note: syntax regressions are covered, execution semantics are not.
