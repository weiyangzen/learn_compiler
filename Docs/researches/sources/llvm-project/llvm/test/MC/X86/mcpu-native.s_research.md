# Research: sources/llvm-project/llvm/test/MC/X86/mcpu-native.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/mcpu-native.s`
Purpose: smoke test that `-mcpu=native` works on x86_64 hosts without emitting diagnostics. Important config: `REQUIRES: host=x86_64-...` and empty-stderr `FileCheck`. Integration role: guards host-CPU detection plumbing in MC; risk is unsupported-host warnings or probe failures surfacing on supported machines.
