# Research: sources/llvm-project/llvm/lib/Target/NVPTX/MCTargetDesc/NVPTXBaseInfo.h

Source group: `group-006540-d250497f2e3f`
Grouped report: `Docs/researches/groups/group-006540-d250497f2e3f_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/MCTargetDesc/NVPTXBaseInfo.h`
- Purpose: small shared NVPTX MC/backend definitions independent of LLVM codegen internals.
- Important symbols/config: re-exports `NVPTXAS` address-space names and defines `NVPTXII` TSFlag bit constants such as `IsTexFlag`, `IsSuldMask`, `IsSustFlag`, `IsSurfTexQueryFlag`, `IsTexModeUnifiedFlag`.
- Dependencies/integration: consumers can decode instruction TSFlags without pulling in full backend headers.
- Risks/study notes: comments explicitly require synchronization with `NVPTXInstrFormats.td`; bit drift would silently break printer/MC behavior.
