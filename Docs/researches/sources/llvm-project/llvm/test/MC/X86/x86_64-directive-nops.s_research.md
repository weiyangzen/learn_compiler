# Research: sources/llvm-project/llvm/test/MC/X86/x86_64-directive-nops.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/X86/x86_64-directive-nops.s`
This file checks `.nops` on x86_64 with varying max-NOP sizes, showing how padding is packed into 1-, 2-, 3-, and 4-byte sequences, with `.nops 4` defaulting to a 4-byte `nopl`. It uses object emission plus disassembly, so the policy is tested at the byte level. Integration role: long-NOP selection logic for 64-bit target defaults. Study note: compare with the i386 file to see target-specific padding strategy differences.
