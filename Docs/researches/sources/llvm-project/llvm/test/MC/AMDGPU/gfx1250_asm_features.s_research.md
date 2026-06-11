# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_features.s

Source group: `group-006804-e0b2054d4877`
Grouped report: `Docs/researches/groups/group-006804-e0b2054d4877_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_features.s`
Purpose: verifies that CPol/cache-policy style operands are order-independent in GFX1250 assembly syntax.

Important symbols/configuration: tests `th:TH_LOAD_NT`, `scope:SCOPE_SE`, and `nv` on `s_load_b32`, `buffer_load_b32`, and `global_load_b32`, permuting their order while expecting identical encodings.

Dependencies: `llvm-mc`/`FileCheck`; parser support for named modifiers and canonical bit assembly.

Integration role: guards parser normalization rather than opcode selection. It ensures modifier collection is semantic, not positional.

Risks: parser changes could accidentally make modifier order significant, duplicate fields overwrite each other incorrectly, or canonical encoding of cache-policy bits drift across instruction classes.

Study notes: only load-family instructions are covered here; the file is specifically about modifier commutativity, not legality ranges.
