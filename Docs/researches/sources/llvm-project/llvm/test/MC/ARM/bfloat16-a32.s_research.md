# Research: sources/llvm-project/llvm/test/MC/ARM/bfloat16-a32.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/bfloat16-a32.s`
- Purpose: positive A32 BF16 encoding coverage for dot-product, matrix multiply/accumulate, and BF16 conversion instructions.
- Important symbols/config: enabled via either `+bf16,+neon` or `+v8.6a`; checks `vdot.bf16`, `vmmla.bf16`, `vcvt.bf16.f32`, conditional scalar converts, `vfmat.bf16`, `vfmab.bf16`, and lane forms using `dN[idx]`.
- Dependencies/integration: validates that both explicit feature enablement paths reach the same encoder behavior; important for ARM extension tables and alias/canonical printing.
- Risks/study notes: matrix ops distinguish full `q` operands from lane-sourced `d` operands, so this file pairs naturally with `errors2` when debugging matcher constraints.
