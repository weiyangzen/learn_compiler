# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_sopp.s

Source group: `group-006770-20b9f68b9b0e`
Grouped report: `Docs/researches/groups/group-006770-20b9f68b9b0e_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_sopp.s`
- Purpose: positive MC encoding/printer regression for GFX11 SOPP-class instructions, driven by `llvm-mc -triple=amdgcn -mcpu=gfx1100 -show-encoding` and `FileCheck`.
- Important coverage: `s_waitcnt`, `s_sendmsg`, `s_delay_alu`, `s_waitcnt_depctr`, `s_wait_event`, and a broad set of fixed/imm SOPP ops such as branches, traps, sleep/prio controls, cache/prefetch ops, and program termination forms.
- Important symbols/config: tests canonical pretty-printing of structured operands like `vmcnt/expcnt/lgkmcnt`, `sendmsg(MSG_...)`, `instid0/instid1/instskip`, `depctr_*` fields, and structured `s_wait_event { dont_wait_export_ready: ... }`.
- Dependencies/integration: exercises the AMDGPU assembler’s operand parser, mnemonic aliasing/canonicalization, and exact byte encodings for GFX11-only control-flow and synchronization instructions.
- Risks: highly brittle to printer spelling changes, field ordering, or bitfield reinterpretation; `s_waitcnt_depctr` especially guards compact field packing and omission of defaulted fields. The visible `s_wait_event ... ; ... a` line also relies on semicolon comment handling remaining permissive.
