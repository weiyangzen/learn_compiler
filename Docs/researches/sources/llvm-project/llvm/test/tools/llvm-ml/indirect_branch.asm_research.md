# Research: sources/llvm-project/llvm/test/tools/llvm-ml/indirect_branch.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/indirect_branch.asm`
Purpose: extensive call/jmp classification test for references to data, procs, externs, structs, locals, and explicit pointer-size annotations across 32/64-bit modes. Important symbols/configuration: uses conditional `ifdef rax` to vary mode-specific declarations; checks direct branch vs indirect memory branch lowering for symbols like `fn_ref`, `fn`, `fn_proc_extern`, struct instances, and word-sized references. Dependencies/integration: this is a core semantic test for symbol typing driving branch operand interpretation and RIP-relative addressing. Risks/study notes: large surface area and easy to regress; especially valuable for distinguishing `[symbol]` as indirect only for data-like symbols, not proc labels.
