# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_sopp.s

Source group: `group-006877-a90b62b50b8c`
Grouped report: `Docs/researches/groups/group-006877-a90b62b50b8c_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_sopp.s`

Purpose: encoding test for GFX7 SOPP instructions, mostly scalar control-flow and side-effect operations carrying a 16-bit immediate or PC-relative branch offset.

Important symbols/configuration:
- Uses the same MC/FileCheck pipeline for `bonaire`.
- Covered instructions include `s_barrier`, `s_branch`, many conditional branches (`s_cbranch_*`), lifecycle/control ops (`s_endpgm`, `s_trap`, `s_sleep`, `s_setprio`, `s_setkill`, `s_sethalt`), message ops (`s_sendmsg`, `s_sendmsghalt`), cache/perf ops (`s_icache_inv`, `s_incperflevel`, `s_decperflevel`), tracing, and `s_waitcnt`.
- Immediate coverage intentionally includes `12609`/`49617` and raw hex values like `0x3141`/`0xc1d1` to confirm encoding and pretty-print behavior.
- `s_waitcnt` is special: the check output expands the raw immediate into decoded fields such as `vmcnt(1) expcnt(4) lgkmcnt(1)`.

Dependencies/integration role:
- Depends on the AMDGPU parser/printer for SOPP opcodes, branch-immediate handling, and waitcnt field decoding.
- Serves as a regression guard for assembler/disassembler stability around control-flow encodings and human-readable canonicalization.

Risks:
- These tests validate emitted bytes, but branch offset semantics and range handling are not explored beyond the shown examples.
- Canonical printed forms (`s_sendmsg 12609`, decoded `s_waitcnt ...`) can fail on printer refactors even if machine bytes stay correct.
- `s_endpgm` with explicit operands (`1`, `65535`) shows operandized syntax; that is easy to overlook because many users expect a zero-operand form only.

Study notes:
- This file is the clearest view of how SOPP immediates are stored directly in the low 16 bits.
- `s_waitcnt` is a printer-decoding test as much as an encoder test.
- Branch families differ mainly in opcode byte, with identical immediate layout.
