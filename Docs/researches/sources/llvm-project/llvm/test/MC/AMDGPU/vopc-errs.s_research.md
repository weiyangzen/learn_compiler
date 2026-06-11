# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vopc-errs.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vopc-errs.s`
- Purpose/config: negative test ensuring `v_cmp_lt_f32_e32 s[0:1], v2, v4` is rejected under generic, Tahiti, and Tonga assembly runs.
- Key coverage/integration/risk: forces 32-bit VOPC encoding with a non-`vcc` result and checks the exact diagnostic location; protects operand-class validation in the AMDGPU MC parser.
