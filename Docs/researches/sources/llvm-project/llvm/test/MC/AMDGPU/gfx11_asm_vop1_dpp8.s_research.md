# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop1_dpp8.s

Source group: `group-006771-c4766e9032be`
Grouped report: `Docs/researches/groups/group-006771-c4766e9032be_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop1_dpp8.s`
Purpose: positive GFX11 VOP1 DPP8 encoding test in `+real-true16` mode. It is the DPP8 counterpart to the large DPP16 test and checks canonical encodings across scalar 32-bit and true-16 instruction forms.

Important configuration and syntax:
- Runs `llvm-mc` for `gfx1100` with `-mattr=+real-true16` and both wavefront sizes.
- Exercises DPP8 selectors via `dpp8:[...]`, `fi`, full 32-bit ops, and true-16 `.l` / `.h` forms.
- Covers the same major opcode families and aliases seen in the DPP16 file, including canonical alias folding in checked output.
- Includes boundary-style operands such as `v255`, `v127.l`, and `v127.h` to pin register-field encoding details.

Dependencies and integration role:
- Tests the AMDGPU MC path for DPP8 parsing/encoding/printing under true16 mode.
- Serves as a regression suite for mode-sensitive operand typing: the same mnemonic may accept `.l` / `.h` here but whole-register fake16 syntax in the companion fake16 file.
- Cross-validates canonicalization for alias mnemonics and true16 subregister display.

Risks and study notes:
- Like the DPP16 file, this is almost entirely positive coverage and relies on exact byte matches.
- DPP8 is simpler than DPP16 in visible syntax, so this file is a good entry point before reading the much larger DPP16 matrix.
- Comparing `.l` and `.h` cases is useful for understanding how half selection changes encoding without changing the mnemonic family.
- Zeroed `dpp8:[0,0,0,0,0,0,0,0]` cases provide clean baselines for spotting which bytes carry operand identity vs DPP payload.
