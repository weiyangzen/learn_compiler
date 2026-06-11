# Research: sources/llvm-project/llvm/test/MC/ELF/sleb.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/sleb.s`
Purpose: verifies signed LEB128 encoding bytes for several boundary values on ELF and Mach-O targets. Dependencies are `llvm-mc` plus `llvm-readobj`; integration role is target-independent data encoding, with study focus on sign-extension boundaries at `63/-64`, `64/-65`, and `8191/-8192`.
