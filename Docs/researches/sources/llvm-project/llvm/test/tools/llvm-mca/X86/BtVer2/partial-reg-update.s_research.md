# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/partial-reg-update.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/partial-reg-update.s`
Classic partial-register case: `imulw %ax, %cx`, `addb %al, %cl`, then `addl %ecx, %ebx`. It demonstrates that a byte update to `CL` holds back a later 32-bit use of `ECX`, making it a concise baseline for this hazard class.
