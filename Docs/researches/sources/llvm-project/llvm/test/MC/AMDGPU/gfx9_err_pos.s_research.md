# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_err_pos.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_err_pos.s`
- Purpose: negative MC test for `gfx900` that verifies both rejection and caret placement for many AMDGPU parser/validator errors.
- Important symbols/config: `RUN: not llvm-mc -triple=amdgcn -mcpu=gfx900 ... | FileCheck --strict-whitespace`; each bad line is paired with exact `CHECK`/`CHECK-NEXT` diagnostics.
- Dependencies: `llvm-mc` AMDGPU assembler front-end and `FileCheck`; exercises parser, operand validation, target-feature gating, and error reporter.
- Integration role: protects diagnostic quality for unsupported operands/modifiers (`null`, `dlc`, `r128`), format/dmask validation, offset range checks, constant-bus rules, malformed `gpr_idx(...)`, and operand-count failures.
- Risks/study notes: very coupled to diagnostic wording and caret columns, so assembler UX changes will break it intentionally; useful map of gfx9-specific rejection paths and expected user-facing errors.
