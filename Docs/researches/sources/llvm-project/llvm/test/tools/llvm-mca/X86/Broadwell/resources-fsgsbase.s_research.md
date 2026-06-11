# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-fsgsbase.s

Source group: `group-007097-cc3f3e5040d7`
Grouped report: `Docs/researches/groups/group-007097-cc3f3e5040d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-fsgsbase.s`
- Purpose: checks `rdfsbase/rdgsbase/wrfsbase/wrgsbase` in 32-bit and 64-bit destination/source forms.
- Important symbols/configuration: all forms are marked as having load+store effects and `U` side effects, with very high latency (`100`) and low throughput (`0.25`).
- Dependencies/integration: validates special-system-instruction modeling rather than normal integer execution; resource distribution is symmetric over ports 0/1/5/6.
- Risks: privilege-like/system-semantics instructions often change classification flags, so `MayLoad`, `MayStore`, or `HasSideEffects` changes would break this test even if performance numbers stay constant.
- Study notes: useful example of how LLVM models architecturally special instructions with conservative side-effect metadata.
