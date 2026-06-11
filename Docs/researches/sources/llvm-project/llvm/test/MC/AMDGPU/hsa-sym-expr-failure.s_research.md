# Research: sources/llvm-project/llvm/test/MC/AMDGPU/hsa-sym-expr-failure.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/hsa-sym-expr-failure.s`
- Purpose: negative test for directives that require immediately resolvable expressions rather than late symbolic fixups.
- Important symbols/config: many `.amdhsa_*` directives use `defined_boolean` before its `.set`, expecting “directive should have resolvable expression”.
- Dependencies: stricter HSA directive evaluator for selected boolean/integer fields on `gfx90a`.
- Integration role: documents boundary between allowed symbolic expressions and fields that must resolve during parse/validation.
- Risks/study notes: especially relevant because other `hsa-sym-exprs-*` files prove many fields do allow deferred resolution; this file marks the exceptions.
