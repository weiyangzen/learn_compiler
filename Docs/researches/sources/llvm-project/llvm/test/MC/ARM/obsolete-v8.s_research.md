# Research: sources/llvm-project/llvm/test/MC/ARM/obsolete-v8.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/obsolete-v8.s`
Negative ARMv8 test for deprecated/removed swap instructions `swp` and `swpb`. The only meaningful dependency is `-triple=armv8`, which must produce “armv7 or earlier” diagnostics. It protects ISA deprecation handling rather than encoding behavior.
