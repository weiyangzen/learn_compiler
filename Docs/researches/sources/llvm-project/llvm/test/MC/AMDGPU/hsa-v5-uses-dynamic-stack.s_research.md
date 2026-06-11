# Research: sources/llvm-project/llvm/test/MC/AMDGPU/hsa-v5-uses-dynamic-stack.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/hsa-v5-uses-dynamic-stack.s`
- Purpose: positive test that `.amdhsa_uses_dynamic_stack` is accepted and reflected in both descriptor bytes and metadata for code object v5 and v6.
- Important symbols/config: same general structure as `hsa-v4.s`, but `complete` sets `.amdhsa_uses_dynamic_stack 1`; metadata includes `.uses_dynamic_stack: true`.
- Dependencies: versioned HSA descriptor handling, metadata emission, and object encoding.
- Integration role: pins the ABI and metadata exposure of dynamic-stack usage across code object versions newer than v4.
- Risks/study notes: dual `RUN` lines for v5 and v6 make this a cross-version compatibility test, not a single-version snapshot.
