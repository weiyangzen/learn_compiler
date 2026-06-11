# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_sopp.s

Source group: `group-006816-08288b9e207c`
Grouped report: `Docs/researches/groups/group-006816-08288b9e207c_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_sopp.s`
- Purpose: MC test for `SOPP` control/wait/message instructions on GFX12, including branching, barriers, delay/wait encodings, termination, priority/perf controls, and trap/message forms.
- Important symbols/configuration: RUN lines explicitly separate `GFX12` and `GFX1200`; the whole file is expected to fail on `gfx1250`, so some instructions are `gfx1200`-only. Notable structured syntax coverage includes `s_delay_alu instid0(...) | instskip(...) | instid1(...)`, `s_wait_alu depctr_*`, `s_sendmsg sendmsg(MSG_...)`, `s_waitcnt vmcnt/expcnt/lgkmcnt`, and `s_wait_event { export_ready: ... }`.
- Dependencies/integration role: depends on `llvm-mc` expression parsing, operand pretty-printing, architecture gating, and FileCheck prefix selection. It anchors exact encodings for branch offsets, wait counters, and message immediates that other AMDGPU tooling relies on.
- Risks/study notes: this file mixes raw immediates with canonical printer output, so many checks are really about normalization, not just encoding. The main architecture-risk points are the `gfx1200`-only instructions (`s_setkill`, some `s_wait_*`, structured `s_wait_event`, baseline `s_waitcnt`) and the fact that pretty-printers may rewrite input into semantic forms.
