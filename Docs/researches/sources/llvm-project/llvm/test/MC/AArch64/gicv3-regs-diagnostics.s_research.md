# Research: sources/llvm-project/llvm/test/MC/AArch64/gicv3-regs-diagnostics.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/gicv3-regs-diagnostics.s`
Purpose: negative tests for GICv3 system-register read/write permissions. Important cases distinguish write-only ICC EOIR/DIR/SGI registers from read-only ICC/ICh status registers; integration is sysreg access-class metadata, with risk around allowing the wrong direction or emitting the wrong diagnostic wording.
