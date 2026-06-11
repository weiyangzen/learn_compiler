# Research: sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/LanguageRuntime/CPlusPlus/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/LanguageRuntime/CPlusPlus/BUILD.gn`
Builds the C++ runtime plugin. It depends on Breakpoint/Core/Interpreter/Symbol/Target/ValueObject and avoids TypeSystem Clang because of a cycle; its role is runtime-specific behaviors like ABI runtime handling, so study should pair it mentally with the C++ language plugin but keep the responsibilities separate.
