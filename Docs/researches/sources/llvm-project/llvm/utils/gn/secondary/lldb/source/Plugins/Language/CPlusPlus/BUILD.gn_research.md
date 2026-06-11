# Research: sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/Language/CPlusPlus/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/Language/CPlusPlus/BUILD.gn`
Builds the C++ language plugin and generates language properties. The source list shows this is the major pretty-printing/type-behavior layer for libc++, libstdc++, and MSVC STL structures; dependency-wise it sits on DataFormatters, CPPRuntime, TypeSystem Clang, Symbol/Target/ValueObject, and the risk is high coupling to evolving library internals.
