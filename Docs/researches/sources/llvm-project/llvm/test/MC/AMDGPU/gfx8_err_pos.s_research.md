# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx8_err_pos.s

Source group: `group-006885-5ae6e486b7f7`
Grouped report: `Docs/researches/groups/group-006885-5ae6e486b7f7_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx8_err_pos.s`
- Purpose: negative MC test for `-mcpu=tonga` that checks not just rejection, but exact diagnostic text and caret position for GFX8-specific operand/modifier errors.
- Important configuration: `not llvm-mc -triple=amdgcn -mcpu=tonga ... | FileCheck %s --strict-whitespace`; `--strict-whitespace` makes the caret-column checks part of the contract.
- Important symbols/cases: unsupported `a16`/`noa16`, out-of-range 20-bit scalar offsets, unsupported `flat ... inst_offset`, image result-width mismatch for `dmask`/`d16`, and generic “not a valid operand” cases on SDWA / `op_sel`.
- Dependencies: assembler diagnostics from `llvm-mc`; matcher behavior from `FileCheck`; AMDGPU MC parser/validator rules are the real implementation under test.
- Integration role: guards user-facing error quality for operand validation paths, especially column reporting that IDEs/tests may rely on.
- Risks: highly brittle to wording and spacing changes; several tests depend on exact operand start columns, so parser pretty-print changes can break them without semantic regressions.
- Study notes: this file is best read as a catalog of targeted validator branches rather than ISA coverage; each sample isolates one failure mode and pins the caret to the offending token.
