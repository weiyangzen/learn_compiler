# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop2_aliases-fake16.s

Source group: `group-006825-fce2702f10ba`
Grouped report: `Docs/researches/groups/group-006825-fce2702f10ba_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop2_aliases-fake16.s`
Purpose: verifies alias canonicalization when `-real-true16` is active, focusing on min/max floating-point spellings.

Important symbols/configuration:
- Single `RUN:` uses `-mattr=+wavefrontsize32,-real-true16`.
- Alias spellings under test are `v_max_f16`, `v_max_f32`, `v_max_f64`, `v_min_f16`, `v_min_f32`, `v_min_f64`.
- Expected output canonicalizes all of them to `v_*_num_*_e32`.

Dependencies:
- `llvm-mc` and `FileCheck`.
- Relies on fake16 mode changing how half-precision operands are written: `v5, v1, v2` rather than `.l`/`.h` lane-qualified operands.

Integration role:
- Confirms assembler-level compatibility aliases remain accepted in fake16 mode while printing the canonical `*_num_*` mnemonics and exact encodings.
- Helps keep front-end spelling behavior stable for tools that ingest or emit older/alternate AMDGPU assembly forms.

Risks:
- Extremely narrow coverage: only min/max aliases, only wave32, only fake16.
- If alias behavior diverges between fake16 and real true16 for other instructions, this file would not catch it.

Study notes:
- The key distinction from the real-true16 alias file is operand syntax, not opcode bytes.
- This is a good reference for how fake16 mode hides half-lane suffixes while still mapping to the same canonical `v_*_num_*` instructions.
