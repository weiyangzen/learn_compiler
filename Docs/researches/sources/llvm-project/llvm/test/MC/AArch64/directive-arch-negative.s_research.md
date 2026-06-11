# Research: sources/llvm-project/llvm/test/MC/AArch64/directive-arch-negative.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/directive-arch-negative.s`
Purpose: negative coverage for `.arch` parsing and feature disabling. Key cases include unknown architecture names/extensions and instructions that should fail after downgrading/removing features like `crypto`, `ras`, `lse`, `cmpbr`, `fprcvt`, `f8f16mm`, and `f8f32mm`; integration is architecture-string parsing + predicate checks.
