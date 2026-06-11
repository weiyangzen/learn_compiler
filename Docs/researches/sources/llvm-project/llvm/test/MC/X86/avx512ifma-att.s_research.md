# Research: sources/llvm-project/llvm/test/MC/X86/avx512ifma-att.s

Source group: `group-006980-f5007c6d9c99`
Grouped report: `Docs/researches/groups/group-006980-f5007c6d9c99_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512ifma-att.s`
This AT&T-syntax test covers full-width AVX512 IFMA encodings for `vpmadd52luq` and `vpmadd52huq`. It checks register forms, masked and zero-masked forms, memory operands, broadcast-from-memory `(%rcx){1to8}`, and displacement limits around compressed vs full displacement encodings (`0x1fc0`, `0x2000`, `-0x2000`, `-0x2040`). The file’s integration role is to lock down EVEX encoding and tuple-scaling behavior for the 52-bit multiply-add instructions in ZMM mode, which matters for big-integer codegen and MC stability. Risks: only assembly emission is exercised, not hardware semantics or mixed-width VL forms. Study note: the boundary cases clearly show where LLVM switches between compact disp8* scaling and full displacement encoding.
