# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/urecpe-diagnostics.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/urecpe-diagnostics.s`
Purpose: diagnostics for predicated reciprocal estimate `urecpe` as exercised here. It rejects non-`/m` predicates, restricted predicates outside `p0..p7`, and non-`.s` element widths; notably one rejection path expects an `instruction requires: sme2p2 or sve2p2` message.
