# Research: sources/llvm-project/llvm/test/MC/AMDGPU/mcexpr_amd.s

Source group: `group-006898-72837bbb2f27`
Grouped report: `Docs/researches/groups/group-006898-72837bbb2f27_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/mcexpr_amd.s`
- Purpose: positive test for AMDGPU-specific assembler expression functions `max(...)` and `or(...)`, plus absolute symbol emission for `.set`.
- Important configuration: one RUN checks textual assembly printing, one emits an object, and `llvm-objdump --syms` verifies resolved absolute symbol values.
- Important symbols: scalar constants (`zero`, `one`, `i64_max`, `i64_min`), derived `.set` symbols using nested `max`/`or`, subexpressions, negative numbers, and extreme 64-bit values.
- Dependencies/integration: depends on expression parsing, constant folding, symbol table emission, pretty-printing of expressions, and correct 64-bit signed/unsigned handling in the assembler.
- Risks/study notes: this file documents evaluator behavior at the edges: single-argument `max/or`, recursive subexpressions, boolean-ish `or`, and interaction with symbols named `max`/`or`. It is a good reference for what the AMDGPU assembler extends beyond generic MC expression syntax.
