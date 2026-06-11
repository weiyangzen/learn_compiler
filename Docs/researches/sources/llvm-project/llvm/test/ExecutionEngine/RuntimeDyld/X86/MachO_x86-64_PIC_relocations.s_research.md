# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/MachO_x86-64_PIC_relocations.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/MachO_x86-64_PIC_relocations.s`
Purpose: comprehensive Mach-O x86_64 PIC relocation suite. Important symbols include `foo`, `main`, `x`, `y`, `eh_frame_test`, dummy externs `ds1`/`ds2`, absolute `abssym`, and subtractor targets `z3a`-`z3d`, `z4`, `z5`, `Lanondiff_1`, `Lanondiff_2`; checks cover PC-relative calls/loads, GOT entries, `__eh_frame`, dummy-extern bypass, absolute symbols, and subtractor relocations. Dependencies/integration: `llvm-mc`, `llvm-rtdyld`, Mach-O triple, and `-dummy-extern` inputs. Risks/study notes: high-value coverage for multiple relocation classes in one file; the distinction between relocations that should apply and the `0xffffffffffffffff` bypass case is especially worth studying.
