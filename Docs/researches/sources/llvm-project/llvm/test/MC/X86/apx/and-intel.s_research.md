# Research: sources/llvm-project/llvm/test/MC/X86/apx/and-intel.s

Source group: `group-006961-f27b7a201686`
Grouped report: `Docs/researches/groups/group-006961-f27b7a201686_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/and-intel.s`
- Purpose: Intel-syntax counterpart to the large AT&T `and` test matrix.
- Important details: validates Intel operand order and required size qualifiers (`byte ptr`, `word ptr`, etc.) for the same immediate/register/memory/APX-3-operand space, again with `{evex}` and `{nf}` variants.
- Integration/risk/study notes: important for front-end parity because Intel syntax expresses the APX third operand differently; useful study point is how identical encodings arise from reordered operands.
