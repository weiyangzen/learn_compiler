# Research: sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/BUILD.gn`
This is the central LLDB plugin registry in GN: it manually enumerates plugin target/name pairs, generates `Plugins.def`, and exposes a `LldbAllPlugins` group. Its integration role is critical because GN lacks CMake’s implicit plugin accumulation; the obvious risk is omission or ordering drift, especially since Windows process plugin initialization is specially ordered and many plugin names are hardcoded strings.
