# Research: sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/Platform/MacOSX/objcxx/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/Platform/MacOSX/objcxx/BUILD.gn`
Builds Objective-C++ support for the macOS platform plugin, currently just simulator support. It links against LLVM Object/Support and uses `-fno-objc-exceptions`; integration-wise it is a private helper sublibrary.
