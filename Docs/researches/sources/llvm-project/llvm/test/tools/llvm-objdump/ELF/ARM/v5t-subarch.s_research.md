# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v5t-subarch.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v5t-subarch.s`
Purpose: sanity test that ARMv5T objects disassemble `clz`. Key config is `.arch armv5t` plus `-triple armv5t-elf`; the check intentionally only pins the encoding. Integration role is sub-arch feature enablement; risk is feature-table drift.
