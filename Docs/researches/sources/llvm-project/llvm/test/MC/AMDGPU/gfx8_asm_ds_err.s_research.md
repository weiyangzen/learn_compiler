# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx8_asm_ds_err.s

Source group: `group-006881-08ca790fe0f9`
Grouped report: `Docs/researches/groups/group-006881-08ca790fe0f9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx8_asm_ds_err.s`
- Purpose: negative assembler coverage for gfx8 DS GWS instructions, specifically rejecting `nogds` on instructions that require `gds`.
- Important configuration: `not llvm-mc -triple=amdgcn -mcpu=tonga %s -filetype=null 2>&1 | FileCheck --implicit-check-not=error: %s`. This asserts failure and suppresses unrelated diagnostics.
- Important symbols/patterns: only `ds_gws_barrier`, `ds_gws_init`, `ds_gws_sema_br`, `ds_gws_sema_p`, `ds_gws_sema_release_all`, and `ds_gws_sema_v` are covered. Each case checks the exact column and message `error: nogds is not allowed`, with and without explicit `offset:65535`.
- Dependencies/integration role: tied to the AMDGPU MC parser’s operand/modifier validation, not just encoding. It complements the positive DS file by locking down mandatory-`gds` syntax rules for the GWS subset.
- Risks: narrow scope. It only tests one invalid modifier class and only for a small instruction family, so other DS validation errors are not represented here.
- Study notes: this file is useful as the clearest visible evidence that some DS mnemonics are syntactically constrained beyond pure opcode encoding, and that error location accuracy is part of the expected behavior.
