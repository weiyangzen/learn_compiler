# Research: sources/llvm-project/llvm/test/MC/X86/apx/inc-intel.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/inc-intel.s`
Intel-syntax equivalent of `inc-att.s`, checking destination-first formatting and explicit size keywords for memory operands. Its integration role is syntax parity for the same EVEX/NF/APX forms; risk is similar brittleness with no extra semantic coverage beyond formatting.
