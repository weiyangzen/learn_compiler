# Research: sources/llvm-project/llvm/test/MC/ARM/speculation-barriers.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/speculation-barriers.s`
Positive/negative feature test for `csdb`, `ssbb`, and `pssbb` in ARMv8-A ARM/Thumb and failure on Thumbv6-M. Important configuration is the architectural baseline rather than specific CPUs. Integration role is simple but current: encoding plus minimum-ISA diagnostics for speculative-execution barriers.
