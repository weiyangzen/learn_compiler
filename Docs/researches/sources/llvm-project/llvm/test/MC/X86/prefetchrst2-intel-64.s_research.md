# Research: sources/llvm-project/llvm/test/MC/X86/prefetchrst2-intel-64.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/prefetchrst2-intel-64.s`
Purpose: Intel-syntax x86_64 counterpart for `prefetchrst2`, including RIP-relative memory. Important config: `byte ptr [rip]` and large indexed displacements. Integration role: parity with AT&T plus RIP formatting; risk is wrong RIP-relative encoding or memory spelling.
