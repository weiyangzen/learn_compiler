# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/PowerPC/mcpu.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/PowerPC/mcpu.s`
Purpose: verifies objdump defaults to `--mcpu=future` on PowerPC so newer instructions like `pld` decode by default, while older `--mcpu=pwr9` leaves them unknown. Key symbol is `_start`; the same source is assembled for both `powerpc64le` and `powerpc`. Integration role is default CPU policy in disassembly; risk is intentional policy shifts.
