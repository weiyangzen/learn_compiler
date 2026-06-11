# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ptrue-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ptrue-diagnostics.s`
Negative MC test for `ptrue` parser diagnostics; `RUN` uses `llvm-mc -triple=aarch64 -show-encoding -mattr=+sve` piped to `FileCheck` and checks bad pattern names (`vl512`, `vl9`) plus invalid numeric patterns (`#-1`, `#32`, `#all`). It integrates with AArch64 SVE operand validation, and the main risk is brittleness to exact error strings and line-relative checks; study note: named pattern parsing and immediate-range checking are distinct paths.
