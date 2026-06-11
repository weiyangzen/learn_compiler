# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-sb.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-sb.s`
Tiny regression for speculation barrier `sb`. It validates the encoding under `+sb` or `+v8.5a` and checks the missing-feature diagnostic. This file is a minimal feature-gate smoke test.
