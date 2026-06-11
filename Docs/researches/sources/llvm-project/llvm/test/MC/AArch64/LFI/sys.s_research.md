# Research: sources/llvm-project/llvm/test/MC/AArch64/LFI/sys.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LFI/sys.s`
This file shows how `svc #0` is lowered under LFI into a callout sequence using `x26` and memory at `[x27, #-8]`, then repairs `x30` afterward. It is a compact regression for system-call interposition rather than raw `svc` encoding. Integration role is triple-specific assembler rewriting; the main study point is that LFI treats syscalls as indirect calls through a trusted trampoline.
