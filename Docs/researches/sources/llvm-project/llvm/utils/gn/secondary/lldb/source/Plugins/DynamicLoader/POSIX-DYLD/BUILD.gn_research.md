# Research: sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/DynamicLoader/POSIX-DYLD/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/DynamicLoader/POSIX-DYLD/BUILD.gn`
Builds the POSIX dynamic-loader plugin with rendezvous handling. It depends on Breakpoint/Core/Host/Process Utility/Symbol/Target and explicitly avoids an `elf-core` dep due to a cycle; its role is shared-object tracking on POSIX inferiors.
