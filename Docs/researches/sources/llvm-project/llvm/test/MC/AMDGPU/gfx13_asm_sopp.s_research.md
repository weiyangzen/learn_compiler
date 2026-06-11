# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_sopp.s

Source group: `group-006856-06a0f3a9d27d`
Grouped report: `Docs/researches/groups/group-006856-06a0f3a9d27d_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_sopp.s`
Purpose: MC regression for GFX13 `SOPP` control-flow, synchronization, message, and wait instructions.

Important symbols/configuration: covers branches (`s_branch`, `s_cbranch_*`), termination/control (`s_endpgm`, `s_endpgm_saved`, `s_code_end`, `s_sethalt`, `s_sleep`, `s_setprio`), messaging (`s_sendmsg`, `s_sendmsghalt` with `sendmsg(...)` enums), traps/perf ops, and many wait forms: `s_wait_alu`, `s_wait_event`, `s_wait_loadcnt`, `s_wait_storecnt`, `s_wait_tensorcnt`, etc. Several instructions demonstrate structured printer decoding from immediates, e.g. `s_wait_alu depctr_*`, `s_delay_alu instid0(...) | instskip(...) | instid1(...)`, and `s_wait_event { export_ready: 0 }`.

Dependencies/integration role: depends on immediate bitfield decoders, enum printers, and special AMDGPU syntax lowering. This file is a central regression net for user-visible canonical disassembly of control instructions.

Risks/study notes: many checks are printer-focused, so they are sensitive to formatting/canonicalization churn. Positive cases dominate; there are no invalid immediate boundary tests. `s_endpgm 0` printing as bare `s_endpgm` is a useful example of canonical omission of default immediates.
