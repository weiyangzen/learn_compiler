# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vintrp-err.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vintrp-err.s`
- Purpose: Negative parser/semantic tests for interpolation-slot and attribute syntax.
- Important symbols/config: Rejects invalid slots (`invalid_param_*`, `p-1`, `p1`, `foo`), malformed `attr` tokens, missing channels, and out-of-range attribute numbers like `attr33`.
- Dependencies: AMDGPU-specific interpolation operand parser.
- Integration role: Preserves user-facing diagnostics for a bespoke syntax family that is not generic assembly grammar.
- Risks: Lexer/parser changes can collapse these into generic errors, losing precise diagnostics that these tests expect.
- Study notes: Distinguish “invalid interpolation slot” from “invalid or missing interpolation attribute/channel” diagnostics.
