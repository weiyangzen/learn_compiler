# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86/ELF_x86_small_pic_relocations_plt.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86/ELF_x86_small_pic_relocations_plt.s`
Purpose: i386 PLT relocation test for external calls. `test_call_extern_plt` calls `external_func@plt + 53`; comments note that on ELF/x86 the PLT call is always optimized away to a direct PC-relative call, but the GOT/PLT entries are still created. Integration role: verifies branch relaxation while preserving GOT entry synthesis. Study note: the explicit `+53` addend checks addend preservation through the optimization.
