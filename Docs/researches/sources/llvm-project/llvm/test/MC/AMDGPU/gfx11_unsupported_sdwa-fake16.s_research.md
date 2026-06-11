# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_unsupported_sdwa-fake16.s

Source group: `group-006803-c1bcabf6bbeb`
Grouped report: `Docs/researches/groups/group-006803-c1bcabf6bbeb_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_unsupported_sdwa-fake16.s`
Purpose: negative test for SDWA forms of selected fake16 operations when `-real-true16` is in effect.

Important symbols/configuration: RUN lines explicitly set `-mattr=-real-true16` plus wave32/wave64. Covered mnemonics are scalar unary math forms like `v_ceil_f16_sdwa`, `v_exp_f16_sdwa`, `v_floor_f16_sdwa`, `v_log_f16_sdwa`, `v_rcp_f16_sdwa`, `v_rsq_f16_sdwa`, `v_sqrt_f16_sdwa`. All expect `sdwa variant of this instruction is not supported`.

Dependencies/integration role: ties SDWA legality to the true16 feature model. This is not a generic SDWA ban; it is specifically about fake16 mode interaction.

Risks: feature-flag behavior is easy to regress if parser feature predicates are refactored. The distinction between fake16 and real-true16 matters for frontend users who rely on exact operand spellings.

Study notes: use this with `gfx11_unsupported_sdwa.s` to separate “unsupported because fake16 mode” from “unsupported SDWA on gfx11 generally.”
