# Research: sources/llvm-project/llvm/test/MC/ARM/neont2-shift-encoding.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neont2-shift-encoding.s`
Thumb-2 generalized shift test for register shifts `vshl`/`vrshl`, immediate shifts `vshl`/`vshr`/`vrshr`, widening shifts `vshll`, and narrowing shifts `vshrn`/`vrshrn`. Important symbols are signed vs unsigned right-shift semantics and max-width immediates (`#64`, etc.). Integration role is broad baseline coverage for NEON shift encodings and immediate range handling.
