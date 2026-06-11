# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/uzp-diagnostics.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/uzp-diagnostics.s`
Negative tests for SME2 `uzp` list forms. The file focuses almost entirely on vector-list invariants: exact list length, consecutive-register layout, first-register alignment for 2-wide and 4-wide groups, and matching element types. It depends on assembler operand parsing rather than encoding logic; study note: compare this with `zip-diagnostics.s`, since both model the same list-validation framework with different mnemonics.
