# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_got_plt_optimizations.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_got_plt_optimizations.s`
Purpose: tests x86-64 GOT/PLT bypass optimizations when targets are in range. `test_call_gotpcrelx` and `test_jmp_gotpcrelx` must rewrite indirect GOTPCREL call/jmp into direct branch opcodes, and `test_call_extern` must relax `@plt` to a direct call. Dependency is `extern_in_range32` placed within 32-bit reach. Integration role: validates post-allocation instruction rewriting, not just relocation values. Risk: opcode bytes make the test sensitive to exact optimization policy.
