# Research: sources/llvm-project/llvm/test/ObjectYAML/wasm/extended_const_expressions.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/wasm/extended_const_expressions.yaml`
Purpose: test support for “extended” global init expressions beyond simple canonical forms. Important symbols are `InitExpr.Extended`, raw `Body`, and the fact that simple `global.get` canonicalizes back to structured `Opcode/Index` while a compound expression stays raw. Risk: over-normalization of expressions losing fidelity.
