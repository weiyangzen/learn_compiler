# Research: sources/mold/src/shrink-sections.cc

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/src/shrink-sections.cc`
Target-gated relaxation support for RISC-V and LoongArch, implementing code shrinking instead of thunk insertion. `shrink_sections` records relocation deltas with `shrink_section`, adjusts defined symbol values via specialized `get_r_delta`, and recomputes executable section sizes; `compute_distance` supplies reachability math while treating absolute symbols conservatively. It integrates late enough that section internals can move without enlarging code; risk is that one-pass relaxation intentionally leaves some secondary opportunities unoptimized and requires precise relocation/symbol shifting to avoid corrupt control flow.
