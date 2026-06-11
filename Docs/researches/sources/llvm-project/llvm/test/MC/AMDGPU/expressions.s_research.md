# Research: sources/llvm-project/llvm/test/MC/AMDGPU/expressions.s

Source group: `group-006755-35947b204b81`
Grouped report: `Docs/researches/groups/group-006755-35947b204b81_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/expressions.s`
Purpose: comprehensive expression semantics test for AMDGPU MC on VI-era syntax. Important symbols cover constant folding, relocatable expressions, fixups, absolute/neg modifiers, inline vs literal immediates, name collisions with tokens/register-like symbols, and explicit rejection of floating-point expressions in integer/immediate contexts. Dependencies are the generic MC expression evaluator, AMDGPU operand parsers, fixup selection, modifier subparsers, and symbol resolution precedence rules. Integration role: this is the central regression suite for “expression as operand” behavior across many instruction classes and special tokens like `gds`. Risks/study notes: it documents multiple precedence rules: registers beat symbols when syntax is register-shaped, unsupported register names should error instead of falling back to symbol lookup, and relocatables are barred from VOP3 modifiers and narrow immediate fields.
