# Research: sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/ABI/X86/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/ABI/X86/BUILD.gn`
Builds the x86 ABI plugin set, covering SysV, Windows, and macOS ABIs for x86/x86_64. It depends on Core/Symbol/Target/ValueObject and TargetParser, and uses source-relative internal includes; study should note this is architecture-specific calling convention and register semantics logic.
