# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/usvdot.s

Source group: `group-006725-58fb550941fc`
Grouped report: `Docs/researches/groups/group-006725-58fb550941fc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/usvdot.s`
Positive encoding/disassembly test for `usvdot`, sampling `vgx4` ZA selectors, 4-register byte lists, and indexed byte lanes. The file verifies both explicit `vgx4` and shorthand slice syntax print canonically as `vgx4`, and it uses aligned list starts like `{z0.b-z3.b}` or `{z28.b-z31.b}` to cover boundary cases. Dependencies are the usual MC tools with `+sme2`. Risk/study note: compared with `usdot.s`, operand space is intentionally smaller, so this file mostly documents the specialized `vgx4` form.
