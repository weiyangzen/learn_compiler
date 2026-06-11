# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vflat_alias.s

Source group: `group-006859-6c303e7c64e0`
Grouped report: `Docs/researches/groups/group-006859-6c303e7c64e0_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vflat_alias.s`
- Purpose: alias/canonicalization test for GFX13 VFLAT mnemonics, ensuring shorthand or legacy spellings assemble correctly and disassemble back to the canonical typed opcode names.
- Configuration: two `RUN` lines do assemble-only and encode/decode round-trip checks for `gfx1310`; there are no negative GPU or wave-size checks here. All verification uses the `GFX13` prefix.
- Important symbols/alias patterns:
  - Generic atomics map to typed canonical forms, e.g. `flat_atomic_add` -> `flat_atomic_add_u32`, `_x2` -> 64-bit forms, `global_atomic_csub` -> `*_sub_clamp_u32`.
  - Memory width aliases normalize `dword`, `dwordx2/3/4` to `b32/b64/b96/b128`.
  - Signed/unsigned byte/short aliases normalize to `i8/u8/i16/u16`, including `d16` and `d16_hi` variants.
  - Transfer aliases compress naming, e.g. `global_load_tr_b64` -> `global_load_tr8_b64`, `global_load_tr_b128` -> `global_load_tr16_b128`.
- Dependencies: same LLVM MC/FileCheck round-trip path as the main test, but focused on mnemonic alias resolution in the AMDGPU assembler/disassembler.
- Integration role: preserves source compatibility for user-written assembly while locking disassembly to one canonical spelling. This is important for stable diagnostics, tests, and downstream tooling that consumes disassembled output.
- Risks:
  - Alias coverage is positive-only; it does not test ambiguous or conflicting spellings.
  - Canonicalization changes in the backend will churn this file heavily even if encoded bytes stay correct.
  - Aliases can hide signedness/width details, so this file is useful for syntax compatibility but weaker as semantic documentation.
- Study notes:
  - `_x2` consistently means the 64-bit or paired-register form.
  - `flat/global/scratch` alias families mirror each other closely; comparing them is a quick way to learn naming conventions.
  - This file complements `gfx13_asm_vflat.s`: the other file proves opcode support and exact bytes, while this one proves accepted surface syntax and canonical printed names.
