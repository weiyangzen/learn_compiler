# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3_from_vop2_dpp8-fake16.s

Source group: `group-006836-c89046eda48c`
Grouped report: `Docs/researches/groups/group-006836-c89046eda48c_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3_from_vop2_dpp8-fake16.s`
Purpose: Companion MC regression test for GFX12 DPP8 forms of the same VOP3-from-VOP2 instruction family, but under `-real-true16` (“fake16”) mode. It checks DPP8 encoding, operand legality, and canonical printing.

Important symbols/configuration:
- `RUN:` lines cover `gfx1200` only, with `wavefrontsize32` and `wavefrontsize64`, using `-real-true16`.
- DPP8 is encoded through `dpp8:[...]`; this file uses mostly the full reverse map `[7,6,5,4,3,2,1,0]` plus all-zero patterns for max-register cases.
- Prefixes again separate valid/invalid behavior: `GFX12`, `W32`, `W64`, `W32-ERR`, `W64-ERR`.
- Fake16 mode uses plain `v5, v1, v2` syntax for half-precision instructions instead of `.l`/`.h` lane selectors; there are no `op_sel` expectations here.
- The same alias canonicalization is checked: `v_cvt_pkrtz_*` disassembles to `v_cvt_pk_rtz_*`, and `v_mul_legacy_f32_*` to `v_mul_dx9_zero_f32_*`.
- `fi` toggling is explicitly tested in many encodings by comparing `0xe9` vs `0xea` byte patterns in expected output.

Dependencies:
- Same core toolchain as the DPP16 file: LLVM MC AMDGPU support, `FileCheck`, and auto-generated check maintenance.
- The test assumes DPP8 syntax/encoding support in the assembler/disassembler.

Integration role:
- Provides the DPP8 regression slice for the same opcode families, ensuring GFX12 MC handles DPP8-specific encoding independently of DPP16.
- Continues wave-size validation for carry/condition operands: single-register carry operands accepted in `W32`, paired operands required in `W64`.
- Verifies scalar source and literal source acceptance alongside vector operands for many ops, plus special operands like `null`, `vcc`, and `ttmp`.

Risks:
- Coverage is systematic but narrow in selector variety: it mostly proves one nontrivial DPP8 pattern and one zero pattern, not the whole DPP8 value space.
- Like the DPP16 file, checks are brittle to harmless formatting or canonicalization changes.
- Because fake16 syntax suppresses `.l`/`.h` detail, this file does not validate half-lane printing behavior; that is delegated to the true16 companion.

Study notes:
- Compare this file with the DPP16 one to isolate what changes between DPP encodings and what changes between `real-true16` and fake16 parsing.
- The main learning value is in operand-class legality and byte-level encoding differences, not in the arithmetic instructions themselves.
- If debugging an assembler regression, use this file to answer: “Does DPP8 work at all for this opcode family under fake16 mode, and does wave-size gating still hold?”
