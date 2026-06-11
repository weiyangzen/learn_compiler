# Research: sources/llvm-project/llvm/test/MC/AMDGPU/lds_direct.s

Source group: `group-006896-9eedc8a52ee9`
Grouped report: `Docs/researches/groups/group-006896-9eedc8a52ee9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/lds_direct.s`
Positive encoding coverage for legal `src_lds_direct` use on `gfx900`. It spans multiple AMDGPU instruction families called out in comments (`VOP1/2/3/3P/VOPC`) and checks both canonical `src_lds_direct` spelling and the `lds_direct` alias, with exact encodings for arithmetic, compare, packed, and lane-read instructions. Its role is to lock down alias parsing plus opcode encoding once operand validation has accepted the form. Risk: coverage is selective rather than exhaustive, so future regressions in unlisted opcodes could slip through.
