# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/orv-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/orv-diagnostics.s`
Purpose: negative tests for vector-reduction `orv`. It constrains valid scalar destinations (`b/h/s/d`), matching source widths, restricted unsuffixed predicates `p0..p7`, and movprfx incompatibility. Risk: reduction ops have unusual scalar destinations, so width validation is the main semantic edge here.
