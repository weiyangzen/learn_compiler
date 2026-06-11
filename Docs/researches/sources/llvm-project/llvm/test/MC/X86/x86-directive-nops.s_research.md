# Research: sources/llvm-project/llvm/test/MC/X86/x86-directive-nops.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/X86/x86-directive-nops.s`
This positive `.nops` test checks that `.nops 4` and `.nops 4, 1` emit four single-byte `nop` instructions on i386. It goes through object emission plus `llvm-objdump -d`, so it validates actual bytes, not just printed assembly. Integration role: directive lowering to machine code. Study note: this is the baseline/simple case before 64-bit long-NOP selection logic.
