# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3p_dpp8.s

Source group: `group-006844-b43dfc6fb12c`
Grouped report: `Docs/researches/groups/group-006844-b43dfc6fb12c_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3p_dpp8.s`
- Purpose: positive encoding test for GFX12 VOP3P instructions with DPP8 lane-selection payloads.
- Important configuration: wave32 and wave64 runs on `gfx1200`; uses both canonical `*_e64_dpp` spellings and ordinary mnemonics that print back as `_e64_dpp`.
- Important symbols/patterns: DPP8 selector arrays; `fi`; `clamp`; `abs`/negation; special handling note for `v_fma_mixlo_f16` op_sel/op_sel_hi constraints.
- Dependencies: DPP8 parser/printer, VOP3P encoder, mixed-FMA feature-bit handling.
- Integration role: verifies that VOP3P + DPP8 combinations assemble, print canonically, and encode correctly, including modifier interactions.
- Risks: only a small subset of the VOP3P space is exercised with DPP8, and the file mixes “realistic” and explicitly test-only cases.
- Study notes: the embedded comment about `v_fma_mixlo_f16` is important: the file intentionally includes a noncanonical feature combination to test raw bit acceptance/printing behavior.
