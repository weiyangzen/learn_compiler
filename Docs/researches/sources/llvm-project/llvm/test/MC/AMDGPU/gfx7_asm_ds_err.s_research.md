# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_ds_err.s

Source group: `group-006874-f5e8cb828bf3`
Grouped report: `Docs/researches/groups/group-006874-f5e8cb828bf3_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_ds_err.s`
Purpose: negative assembler test for GFX7 DS global-wave-sync instructions, specifically that `nogds` is rejected.

Important symbols/configuration:
- `RUN: not llvm-mc -triple=amdgcn -mcpu=bonaire %s -filetype=null 2>&1 | FileCheck --implicit-check-not=error: %s`
- Covered instructions: `ds_gws_barrier`, `ds_gws_init`, `ds_gws_sema_br`, `ds_gws_sema_p`, `ds_gws_sema_release_all`, `ds_gws_sema_v`.
- Each `CHECK` asserts exact diagnostic text and column location: `error: nogds is not allowed`.

Dependencies:
- LLVM AMDGPU parser diagnostics.
- `FileCheck` with `--implicit-check-not=error:` to ensure only the expected errors appear.

Integration role:
- Guards the semantic rule that these GWS instructions must use GDS semantics and cannot take the `nogds` modifier.
- Prevents parser regressions where illegal modifiers might silently assemble.

Risks:
- Line/column-based diagnostics are brittle if tokenization or wording changes.
- Coverage is intentionally narrow: it checks `nogds`, not every other invalid modifier or missing-required-modifier scenario.

Study notes:
- This file complements `gfx7_asm_ds.s`: positive GWS coverage there, mandatory-error coverage here.
- Good reference for how LLVM MC negative tests pin both message content and source position.
