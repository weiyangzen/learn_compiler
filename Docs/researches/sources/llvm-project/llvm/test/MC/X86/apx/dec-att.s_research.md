# Research: sources/llvm-project/llvm/test/MC/X86/apx/dec-att.s

Source group: `group-006962-9a4c16cb3a54`
Grouped report: `Docs/researches/groups/group-006962-9a4c16cb3a54_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/dec-att.s`
- Purpose: Tests APX EVEX `dec` in AT&T syntax for unary forms and APX two-destination forms, both register and memory, with optional `{nf}` no-flags decoration.
- Important details: `{evex} dec* reg/mem` and `{nf}` versions validate EVEX unary encodings, while `dec* src, dst` checks APX 3-operand-style writeback forms; i386 rejection is enforced. Integration-wise this guards flag-control and APX generalized unary arithmetic encoding; risk is conflating unary legacy semantics with new explicit-destination APX forms.
