# Research: sources/llvm-project/llvm/test/MC/AMDGPU/ds.s

Source group: `group-006755-35947b204b81`
Grouped report: `Docs/researches/groups/group-006755-35947b204b81_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/ds.s`
Purpose: core DS encoding matrix across SI/CI/VI, including offsets, many DS opcodes, GDS forms, 32/64/128-bit accesses, return variants, and swizzle encodings. Important configuration comes from multiple RUN lines with different `-mcpu` and negative prefixes (`NOSI`, `NOSICI`), plus explicit comparisons of opcode bytes between SICI and VI. Dependencies are the DS instruction tables, operand-size parsing, swizzle macro lowering, GDS token handling, and literal offset packing. Integration role: this is a high-value regression corpus for DS ABI encoding differences by architecture generation. Risks/study notes: it contains some syntactically odd but intentional lines (`ds_wrxchg2st64_rtn_b32 v[8:9] v2...`, similar for `ds_dec_rtn_u64`) that likely stress permissive parsing and should be preserved carefully.
