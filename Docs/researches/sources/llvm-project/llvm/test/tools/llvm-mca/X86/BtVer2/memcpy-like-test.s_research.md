# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/memcpy-like-test.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/memcpy-like-test.s`
Memcpy-like sequence under default alias rules, expected to sustain almost 2 IPC. Its role is to keep the happy-path overlapping of independent loads and stores stable; comparing it to `load-store-alias.s` is the main study route.
