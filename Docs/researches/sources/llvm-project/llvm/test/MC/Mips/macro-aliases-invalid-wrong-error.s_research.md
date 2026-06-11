# Research: sources/llvm-project/llvm/test/MC/Mips/macro-aliases-invalid-wrong-error.s

Source group: `group-006921-9368bda890ca`
Grouped report: `Docs/researches/groups/group-006921-9368bda890ca_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-aliases-invalid-wrong-error.s`
- Purpose/config/deps/integration: Negative parser/diagnostic test for `subu` alias forms on O32 and N64 triples. It ensures non-constant operands like `%lo($start)`, bare symbols, `end + 4`, invalid register names such as `$a4`, and plain `sp` produce the expected error class and line mapping.
- Risks/study notes: This is tightly coupled to exact diagnostic wording (`unexpected token` vs `unknown token in expression`) and line-number math, so benign parser cleanup can break it. It is mainly about front-end alias validation, not encoding.
