# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vop3-vop1-nosrc.s

Source group: `group-006901-ff3a1f982590`
Grouped report: `Docs/researches/groups/group-006901-ff3a1f982590_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop3-vop1-nosrc.s`
- **Purpose:** Regression test for no-source VOP1 instructions forced into e64 spelling/encoding, currently marked as known-broken.
- **Important symbols/configuration:** Targets `tahiti` and `tonga`, but the whole file is `XFAIL: *`. Comments note a known printing issue: assembler/disassembler should print `_e64` suffixes consistently, and this file exists until `vop3.s` can absorb the fixed behavior.
- **Dependencies:** Uses `llvm-mc` and `FileCheck`, but primarily as a placeholder around printer behavior for `v_nop_e64` and `v_clrexcp_e64`.
- **Integration role:** Tracks an unresolved MC/disassembly presentation bug, not a stable feature contract.
- **Risks:** Because it is globally XFAILed and explicitly temporary, it can hide regressions or drift indefinitely unless someone removes it after the printer fix.
- **Study notes:** Treat this as debt documentation. The real semantic coverage for these instructions is duplicated more usefully in `vop3.s`.
