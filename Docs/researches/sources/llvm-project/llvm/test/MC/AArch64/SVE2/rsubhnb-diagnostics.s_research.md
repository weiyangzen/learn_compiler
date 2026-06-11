# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/rsubhnb-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/rsubhnb-diagnostics.s`
Purpose: negative tests for `rsubhnb`, rejecting illegal same-width operands and forbidding use after either plain or predicated `movprfx`. Integration role is validator coverage for rounding subtract-narrow-bottom. Study note: this family follows the same width ladder as `raddhnb`, just with subtraction semantics.
