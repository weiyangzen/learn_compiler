# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_from_vop2.s

Source group: `group-006763-4f43ea746067`
Grouped report: `Docs/researches/groups/group-006763-4f43ea746067_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_from_vop2.s`
Purpose: real-true16 version of the VOP2-to-VOP3 E64 numeric min/max tests.

Important symbols/configuration: same `v_max_num`/`v_min_num` coverage, but half-register syntax is explicit for `f16` via `.l`/`.h` and `op_sel:[...]` printing. Includes high-half destination/source cases and round-trip verification.

Dependencies/integration: validates true16 parsing/printer behavior layered on top of the same VOP3 encoding path.

Risks/study notes: the extra value versus fake16 is the exact mapping between half-register spellings and `op_sel` bits. This is the file to study for how `.h` operands canonicalize.
