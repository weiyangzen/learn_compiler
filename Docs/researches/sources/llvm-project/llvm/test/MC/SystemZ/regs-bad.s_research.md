# Research: sources/llvm-project/llvm/test/MC/SystemZ/regs-bad.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/regs-bad.s`
Large negative operand-parsing suite for SystemZ registers and addressing forms: wrong register classes for GR/FP/access/control instructions, invalid register pairs for 128-bit operands, bad `.insn` register-class acceptance, and invalid `.cfi_offset` register syntax. It depends on operand-class definitions, register parser aliases, `.cfi_*` handling, and diagnostic emission; integration role is protecting the MC parser’s ABI-relevant register typing. Risk/study note: it covers many edge classes in one file, so failures can signal broad parser regressions rather than a single instruction bug.
