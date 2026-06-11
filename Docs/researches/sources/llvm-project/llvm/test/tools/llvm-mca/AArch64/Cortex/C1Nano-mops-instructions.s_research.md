# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-mops-instructions.s

Source group: `group-007022-81655283fc2e`
Grouped report: `Docs/researches/groups/group-007022-81655283fc2e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-mops-instructions.s`
- Purpose: exhaustive instruction-table regression for AArch64 MOPS copy/set instructions and their alias/writeback variants on C1 Nano.
- Configuration: RUN reads `../Inputs/mops-instructions.s`; the few visible instructions near the top are only illustrative, while the checks cover a much larger expanded opcode set including `cpyfp*`, `cpyfm*`, `cpyfe*`, `cpyp*`, `cpym*`, `cpye*`, `set*`, `setg*`, and `xzr` special cases.
- Important symbols: every instruction is `HasSideEffects (U)` and most are both load/store-like (`MayLoad`/`MayStore` for copy forms, store-only for `set*`). Pressure is concentrated on `C1NanoUnitALU0/1` plus `C1NanoUnitLdSt`; no `Ld1` use appears.
- Integration role: validates alias expansion and scheduler classification for FEAT_MOPS instructions, including timing differences between `p`, `m`, and `e` families and between ordinary vs tagged/global set forms.
- Risks: very brittle due to volume and specificity; small alias-name or cost-model adjustments will cause massive diffs. Because the source stdin is external, this file mainly documents expected output rather than the authoritative instruction list.
- Study notes: the model groups MOPS into three rough cost tiers: `cpyp`/`setp`/`setgp` are heaviest, `cpyfp` is intermediate, and `cpyfm`/`cpyfe`/`cpym`/`cpye`/`setm`/`sete`/`setgm`/`setge` are lightest.
