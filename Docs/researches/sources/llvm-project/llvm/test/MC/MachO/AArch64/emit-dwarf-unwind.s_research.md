# Research: sources/llvm-project/llvm/test/MC/MachO/AArch64/emit-dwarf-unwind.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/AArch64/emit-dwarf-unwind.s`
Purpose: regression test for Mach-O unwind selection on Darwin, checking when LLVM emits compact unwind only vs DWARF FDEs. Important symbols are `_main` and `_foo`; `_foo` uses `.cfi_escape 0x2e, 0x10` to force `DW_CFA_GNU_args_size`, which compact unwind cannot represent. Dependencies are `llvm-mc`, `llvm-objdump --dwarf=frames`, and `FileCheck`; study note: this is really testing policy around `--emit-dwarf-unwind` and unsupported CFI opcodes, with risk of regressions when unwind lowering changes.
