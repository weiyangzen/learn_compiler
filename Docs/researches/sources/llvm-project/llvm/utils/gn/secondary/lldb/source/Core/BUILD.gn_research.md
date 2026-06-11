# Research: sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Core/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Core/BUILD.gn`
Builds `lldbCore` and generates property defs plus `SafeAutoloadPaths.inc`. It sits at the center of LLDB, depending on Host, Utility, ValueObject, LLVM support/telemetry/TargetParser, and Clang Driver, while several higher-level deps are commented out due to cycles; study should focus on generated property infrastructure and the fact that Core deliberately tolerates incomplete layering.
