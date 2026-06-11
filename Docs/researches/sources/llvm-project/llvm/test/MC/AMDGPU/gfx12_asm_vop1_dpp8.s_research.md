# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop1_dpp8.s

Source group: `group-006822-d5c110807087`
Grouped report: `Docs/researches/groups/group-006822-d5c110807087_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop1_dpp8.s`
Purpose: positive MC assembler coverage for GFX12 VOP1 instructions using `dpp8` modifiers under real true16 mode. The `RUN:` lines test `gfx1200` and `gfx1250`, both wavefront sizes, with `+real-true16`, then verify exact assembly printing and byte encodings.

Important symbols/configuration: `dpp8:[...]` is the primary permutation control, with `fi` toggled on many cases. Unlike the fake16 variant, half-precision instructions explicitly cover both `.l` and `.h` operand forms, and the expected encodings show the lane-selection bits moving accordingly. The same canonical-alias behavior is exercised here too: shorthand mnemonics are expected to print as canonical opcode names in checked output.

Dependencies/integration role: this file complements the DPP16 test by covering the DPP8 operand form for the same GFX12 VOP1 space, and complements the fake16 file by proving real-true16 lane-qualified parsing/encoding. Together they pin down assembler behavior across mode flags, operand spellings, and GPU targets.

Risks/study notes: like the companion tests, this is a generated, exact-byte regression file, so it is sensitive to any intended printer or encoding-table updates. It gives excellent breadth across opcodes and lane forms, but no negative coverage or execution semantics. Study it side-by-side with `gfx12_asm_vop1_dpp8-fake16.s` to isolate the true16-specific `.l`/`.h` behavior, and with `gfx12_asm_vop1_dpp16.s` to separate DPP8 permutation encoding from DPP16 row/quad control encoding.
