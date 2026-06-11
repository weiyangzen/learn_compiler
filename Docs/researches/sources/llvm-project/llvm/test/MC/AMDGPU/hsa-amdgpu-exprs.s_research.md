# Research: sources/llvm-project/llvm/test/MC/AMDGPU/hsa-amdgpu-exprs.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/hsa-amdgpu-exprs.s`
- Purpose: positive HSA test showing `.amdhsa_*` directives accept symbolic expressions using builtins like `max(...)`.
- Important symbols/config: `.amdhsa_private_segment_fixed_size max(7, callee1.private_seg_size, callee2.private_seg_size)` with `.set` definitions placed later; checked in asm text and resolved `.rodata` bytes.
- Dependencies: HSA kernel-descriptor emission, expression parser/evaluator, object emission, and `llvm-objdump`.
- Integration role: confirms deferred resolution from symbolic metadata expressions into descriptor fields for `gfx90a`.
- Risks/study notes: small but important because metadata directives are stricter than normal assembler expressions elsewhere; this file shows at least this field supports symbolic max expressions.
