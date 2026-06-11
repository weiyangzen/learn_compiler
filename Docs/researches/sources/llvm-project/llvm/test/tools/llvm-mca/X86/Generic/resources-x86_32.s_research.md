# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-x86_32.s

Source group: `group-007111-aac5b65384cd`
Grouped report: `Docs/researches/groups/group-007111-aac5b65384cd_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-x86_32.s`
- Purpose: regression test for legacy 32-bit-only or obsolete X86 instructions under `-mtriple=i686-unknown-unknown`.
- Important coverage: ASCII adjust family (`aaa`, `aad`, `aam`, `aas`), `bound`, decimal adjust (`daa`, `das`), `into`, `leave`, and undocumented/legacy `salc`.
- Visible configuration details: unlike the other files, this one explicitly switches to 32-bit triple. Most instructions are modeled with synthetic high latency `100` and low throughput `0.33`, indicating fallback/limited modeling; `bound`, `into`, and `salc` are flagged side-effecting or unusual, and `leave` is the only one with meaningful load/resource behavior (`3` uops, `MayLoad`).
- Dependencies/integration: same `llvm-mca`/`FileCheck` framework, but intentionally targets the 32-bit decoder/model path.
- Risks/study notes: this is a legacy/edge-case coverage file more than a performance-accuracy benchmark. It is useful for making sure obsolete instructions remain parsable and printable, even if modeled coarsely.
