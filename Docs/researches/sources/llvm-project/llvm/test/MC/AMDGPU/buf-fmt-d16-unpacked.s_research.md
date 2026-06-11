# Research: sources/llvm-project/llvm/test/MC/AMDGPU/buf-fmt-d16-unpacked.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/buf-fmt-d16-unpacked.s`
Purpose: verifies unpacked-D16 buffer/tbuffer format operand expectations on fiji and rejection on packed-D16 targets.
Important symbols/configuration: `xy/xyz/xyzw` forms require `v[1:2]`, `v[1:3]`, `v[1:4]` rather than compressed packed groupings.
Dependencies/integration: same instruction mnemonics as the packed file, but different operand arity rules by GPU generation.
Risks/study notes: best read side-by-side with the packed variant.
