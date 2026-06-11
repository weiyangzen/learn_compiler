# Research: sources/llvm-project/llvm/test/MC/AMDGPU/wave32.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/wave32.s`
- Purpose/config: dual-mode GFX10 test comparing `+wavefrontsize32` vs `+wavefrontsize64` acceptance, encodings, and diagnostics.
- Key coverage/integration/risk: focuses on wave-sensitive register semantics (`vcc_lo` vs `vcc`, scalar compare destinations, carry-out instructions, SDWA VOPC/VOP2 forms, and a noted TODO-GFX10 encoding mismatch); this protects mode-dependent operand validation and default operand insertion.
