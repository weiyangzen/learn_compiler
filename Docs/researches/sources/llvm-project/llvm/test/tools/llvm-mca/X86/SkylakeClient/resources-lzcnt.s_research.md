# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-lzcnt.s

Source group: `group-007145-8547c50f7438`
Grouped report: `Docs/researches/groups/group-007145-8547c50f7438_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-lzcnt.s`
Focused test for `lzcntw/l/q` register and memory forms. Important checks mirror `popcnt`/`tzcnt`: register forms are 1 uOp, 3-cycle latency, 1.00 throughput on port 1; memory forms add a load uOp and reach 8-cycle latency. Integration role is narrow bit-count scheduling coverage for Skylake. Risk is small, but the similarity to related count instructions makes this a quick consistency check across instruction families.
