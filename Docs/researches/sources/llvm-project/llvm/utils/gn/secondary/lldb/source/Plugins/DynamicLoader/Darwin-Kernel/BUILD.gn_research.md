# Research: sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/DynamicLoader/Darwin-Kernel/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/DynamicLoader/Darwin-Kernel/BUILD.gn`
Builds the Darwin kernel dynamic-loader plugin and generates plugin property defs. It depends broadly on Breakpoint/Core/Host/Interpreter/Symbol/Target/Utility, while a MacOSX platform dep is commented out due to a cycle; study should note both the generated-property pattern and the recurring cycle workaround.
