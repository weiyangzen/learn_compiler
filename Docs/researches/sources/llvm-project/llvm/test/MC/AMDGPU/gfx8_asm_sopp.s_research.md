# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx8_asm_sopp.s

Source group: `group-006884-a0d043e1060e`
Grouped report: `Docs/researches/groups/group-006884-a0d043e1060e_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx8_asm_sopp.s`
Purpose: encoding test for GFX8 `SOPP` scalar control-flow and side-effect instructions, primarily branch/control instructions carrying a 16-bit immediate field or no operands.

Important symbols/configuration:
- Instructions covered: unconditional and conditional branches (`s_branch`, `s_cbranch_*`), program termination (`s_endpgm`, `s_endpgm_saved`), synchronization/cache ops (`s_barrier`, `s_icache_inv`, `s_waitcnt`, `s_wakeup`), control-state updates (`s_sethalt`, `s_setkill`, `s_setprio`, `s_sleep`), messaging (`s_sendmsg`, `s_sendmsghalt`), tracing/traps, perf-level controls, and GPR-index mode controls.
- Immediate tests use both `12609/0x3141` and `49617/0xc1d1`, verifying raw 16-bit payload encoding.
- Several lines validate assembler pretty-print canonicalization rather than just byte layout:
  - `s_set_gpr_idx_mode 0xF` prints as `gpr_idx(SRC0,SRC1,SRC2,DST)`.
  - `s_waitcnt 0x3141` prints decoded wait counters (`vmcnt`, `expcnt`, `lgkmcnt`).
  - `s_sendmsg` inputs are printed back as decimal immediates.

Dependencies/integration role:
- Depends on AMDGPU MC parsing/encoding plus pretty-printers for waitcnt, GPR index mode, and message/control immediates.
- Acts as a compact regression suite for control-transfer and machine-state instructions that are especially sensitive to opcode-number drift.

Risks:
- This file checks decoded textual forms, not just raw bytes, so printer changes can fail tests even when encoding is unchanged.
- `s_endpgm` is tested both operandless and with explicit immediates, which can expose parser ambiguity around optional operands.
- `s_waitcnt` decoding is packed-field logic and historically easy to regress when wait counter semantics evolve.

Study notes:
- The low 16 bits generally carry the immediate/control payload; the high halfword identifies the specific SOPP opcode.
- Group the `s_cbranch_*` rows together to understand how LLVM maps scalar condition sources (`scc`, `vcc`, `exec`, debug flags) onto adjacent opcodes.
- `s_set_gpr_idx_mode` and `s_set_gpr_idx_off` pair naturally with the `s_set_gpr_idx_on` coverage in the SOPC file.
