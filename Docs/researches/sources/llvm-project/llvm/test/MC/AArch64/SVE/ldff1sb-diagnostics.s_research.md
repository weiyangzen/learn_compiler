# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1sb-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1sb-diagnostics.s`
Negative diagnostics for signed-byte first-fault loads `ldff1sb`. The file rejects `.b` results, enforces `p0..p7`, scalar+scalar no-shift indexing, scalar+vector rules without explicit `lsl`, vector+immediate bounds `[0, 31]`, and `movprfx` adjacency errors.
