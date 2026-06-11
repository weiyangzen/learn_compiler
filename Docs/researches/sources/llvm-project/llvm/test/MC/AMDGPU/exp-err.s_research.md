# Research: sources/llvm-project/llvm/test/MC/AMDGPU/exp-err.s

Source group: `group-006755-35947b204b81`
Grouped report: `Docs/researches/groups/group-006755-35947b204b81_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/exp-err.s`
Purpose: broad negative test for export instruction target names, operand classes, operand counts, and generation-specific export semantics. Important coverage includes invalid targets (`mrt8`, malformed `param*`/`pos*` names), SGPR/vector-pair/literal operands in export slots, and GFX11 restrictions on `null`, `param*`, `vm`, and `compr` forms. Dependencies are export target name parsing, target feature tables, and exact diagnostics from the MC parser. Integration role: this is the main guardrail for export syntax drift across older and newer AMDGPU generations. Risks/study notes: it encodes a meaningful semantic change at GFX11 where previously legal export targets/modifiers become unsupported.
