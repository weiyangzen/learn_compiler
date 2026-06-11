# Research: sources/llvm-project/llvm/test/MC/X86/avx_vnni_int8-32-intel.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx_vnni_int8-32-intel.s`
Purpose: Intel-syntax twin of the previous test, adding `-x86-asm-syntax=intel -output-asm-variant=1`. Important symbols/config: same six AVX-VNNI-INT8 mnemonics, explicit `xmmword ptr`/`ymmword ptr` sizes, and the same displacement/base/index cases. Integration role: validates Intel parser/printer parity with AT&T encodings; risk/study note: useful for syntax-layer regressions, but still only checks assembly-to-bytes.
