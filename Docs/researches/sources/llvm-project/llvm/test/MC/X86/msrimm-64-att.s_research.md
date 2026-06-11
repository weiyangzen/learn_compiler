# Research: sources/llvm-project/llvm/test/MC/X86/msrimm-64-att.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/msrimm-64-att.s`
Purpose: covers immediate-form MSR instructions `rdmsr` and `wrmsrns` in AT&T syntax, and verifies they are rejected in 32-bit mode. Important config: `ERROR-COUNT-2` and encodings using `%r9` plus immediate `$123`. Integration role: validates 64-bit-only opcode exposure and operand ordering; risk is 32-bit leakage or swapped immediate/register handling.
