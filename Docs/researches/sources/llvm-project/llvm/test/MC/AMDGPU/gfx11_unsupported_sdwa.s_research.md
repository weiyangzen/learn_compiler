# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_unsupported_sdwa.s

Source group: `group-006803-c1bcabf6bbeb`
Grouped report: `Docs/researches/groups/group-006803-c1bcabf6bbeb_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_unsupported_sdwa.s`
Purpose: broad negative test for SDWA variants rejected on GFX11 when `+real-true16` is enabled.

Important symbols/configuration: two RUN lines with `-mattr=+real-true16`; expected diagnostic is uniformly `sdwa variant of this instruction is not supported`. Coverage is extensive: arithmetic, logical ops, comparisons and compare-with-exec forms, conversions, transcendental/unary ops, packed/legacy ops, move variants, and fake16/true16 forms.

Dependencies/integration role: variant-level capability filter for SDWA on gfx1100. It complements general unsupported tests by proving the base opcode may exist while SDWA presentation is forbidden.

Risks: extremely broad enumeration makes this file sensitive to any SDWA parsing or mnemonic canonicalization change. Some cases include unusual operands (`exec_hi`, `flat_scratch`, lane suffixes like `.l`, immediates) to ensure rejection happens at variant gating, not earlier parsing failures.

Study notes: this is the strongest visible statement that SDWA syntax is broadly unavailable on gfx11, even under `+real-true16`. The operand diversity is deliberate: it keeps the test from passing for the wrong reason.
