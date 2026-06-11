# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vopc-vi.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vopc-vi.s`
- Purpose/config: VI-only acceptance test for many 16-bit VOPC compare opcodes on `fiji`, with Tahiti/Hawaii expected to reject them.
- Key coverage/integration/risk: maps individual mnemonics like `v_cmp_*_{f16,i16,u16}` and `v_cmpx_*` to exact E32 encodings while checking “instruction not supported” on older GPUs; useful study file for opcode-space expansion from CI/SI to VI.
