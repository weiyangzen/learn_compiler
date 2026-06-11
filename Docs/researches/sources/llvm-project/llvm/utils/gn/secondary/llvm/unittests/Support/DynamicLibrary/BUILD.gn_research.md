# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/Support/DynamicLibrary/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/Support/DynamicLibrary/BUILD.gn`
Provides `dynlib_add_module` template to build `PipSqueak` and `SecondLib` loadable modules next to the test binary, then builds `DynamicLibraryTests` with `Support` and config headers. ELF-like hosts export symbols via `-rdynamic`. Risk/study: dynamic-loading path/layout assumptions are explicit and critical.
