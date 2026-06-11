# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop1_dpp8-fake16.s

Source group: `group-006822-d5c110807087`
Grouped report: `Docs/researches/groups/group-006822-d5c110807087_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop1_dpp8-fake16.s`
Purpose: positive MC assembler coverage for the same GFX12 VOP1 family, but specifically for `dpp8` syntax when `-real-true16` is enabled. The `RUN:` lines restrict execution to `gfx1200` and both wavefront sizes, then verify encodings with `FileCheck`.

Important symbols/configuration: the central knob is `-mattr=-real-true16`. Under that mode, half-precision instructions are written with whole-register operands like `v5, v1` instead of `.l`/`.h` lane-qualified operands. The file checks `dpp8:[...]` lane maps and `fi` handling, including edge patterns like all-zero lane selection and full reverse `[7,6,5,4,3,2,1,0]`. It also preserves the alias checks seen elsewhere, for example `v_cvt_flr_i32_f32` printing as `v_cvt_floor_i32_f32` and `v_ffbh_*`/`v_ffbl_b32` printing as their canonical forms.

Dependencies/integration role: this test targets the AMDGPU MC parser/encoder path for GFX12 fake16 mode, ensuring operand parsing and emitted bytes differ appropriately from real-true16 mode while sharing the same opcode family. It complements the true16 test by proving the assembler still accepts legacy-looking half forms.

Risks/study notes: the file is strong on encoding coverage but only for successful parses. It does not prove rejection of `.l`/`.h` in fake16 mode, nor does it validate any semantic distinction beyond encoding bytes. The main study value is mode sensitivity: compare this file against the true16 `dpp8` file to see exactly how operand spelling collapses when `real-true16` is disabled.
