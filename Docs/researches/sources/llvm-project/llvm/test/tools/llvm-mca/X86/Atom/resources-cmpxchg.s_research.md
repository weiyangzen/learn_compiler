# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Atom/resources-cmpxchg.s

Source group: `group-007086-589ef5f18ed2`
Grouped report: `Docs/researches/groups/group-007086-589ef5f18ed2_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Atom/resources-cmpxchg.s`
- Purpose: checks Atom modeling of `cmpxchg8b`/`cmpxchg16b`, with and without `lock`.
- Important symbols/data: both instructions are marked `MayLoad` and `MayStore`; `cmpxchg8b` checks as latency `18`, throughput `9.00`, and `cmpxchg16b` as latency `22`, throughput `11.00`.
- Dependencies/integration: depends on `llvm-mca`’s Atom backend recognizing these read-modify-write instructions and printing matching resource pressure on both `AtomPort0` and `AtomPort1`.
- Study note: the locked and unlocked forms intentionally check identically here, so this file is guarding the scheduling table entry shape rather than any extra coherence penalty modeling.
- Risk: only four cases are covered, so width coverage is good but there is no surrounding coverage for register-based `cmpxchg` variants or semantic effects.
