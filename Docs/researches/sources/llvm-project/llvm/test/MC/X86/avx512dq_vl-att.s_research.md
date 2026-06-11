# Research: sources/llvm-project/llvm/test/MC/X86/avx512dq_vl-att.s

Source group: `group-006977-043ab3472841`
Grouped report: `Docs/researches/groups/group-006977-043ab3472841_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512dq_vl-att.s`
Purpose: MC-layer regression test for AVX-512DQ with VL in AT&T syntax. It drives `llvm-mc -triple x86_64 -show-encoding` and uses `FileCheck` to lock both pretty-printed assembly and exact EVEX byte encodings.

Important symbols/configuration:
- `# RUN:` uses the X86 MC assembler only; no codegen or execution.
- `# CHECK:` pairs each source instruction with an expected normalized disassembly string and byte array.
- Coverage is broad: arithmetic/logic (`vpmullq`, `vand*`, `vor*`, `vxor*`), broadcasts (`vbroadcastf64x2`, `vbroadcasti64x2`, `vbroadcasti32x2`, `vbroadcastf32x2`), range/reduce (`vrange*`, `vreduce*`), conversions (`vcvt*qq*`, `vcvtuqq*`, `vcvtqq2*`), lane insert/extract (`vinsert*64x2`, `vextract*64x2`), and classification (`vfpclass*`).
- Encodings explicitly vary EVEX features: writemasks `%kN`, zeroing `{z}`, broadcast forms `{1to2}`, `{1to4}`, `{1to8}`, immediate operands, and displacement boundaries.
- Addressing cases include plain base, SIB (`291(%rax,%r14,8)` / `4660(...)`), compressed-disp edge values, and an address-size override case using `%ecx` that checks the `0x67` prefix.

Dependencies:
- `llvm-mc` X86 parser/encoder/printer.
- `FileCheck`.
- The underlying AVX-512DQ/VL instruction definitions and EVEX compression rules inside LLVM MC.

Integration role:
- This is a binary-tooling correctness test for assembler/disassembler behavior, not runtime semantics.
- It protects canonical AT&T parsing/printing and exact machine-code emission for many instruction families that share EVEX encoding machinery.

Risks:
- Very high duplication makes maintenance brittle; one printer or encoding rule change can require large synchronized edits.
- Coverage is example-based, so it is strong on selected boundary cases but cannot prove all operand combinations.
- A few repeated check blocks and mnemonic variants like `vcvtqq2psx`/`vcvtqq2psy` and `vfpclasspdx`/`pdy` indicate alias/canonicalization behavior that can be easy to regress subtly.

Study notes:
- The displacement pairs (`2032/2048`, `4064/4096`, negative mirrors) are there to verify EVEX compressed-disp thresholds.
- The `123`/`171` immediates are test values for immediate-bearing instructions, not semantic corner cases.
- The file is best read as a matrix over vector width, masking, broadcast, and memory addressing rather than as a linear instruction list.
