# Research: sources/llvm-project/llvm/utils/gn/secondary/clang/unittests/Interpreter/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang/unittests/Interpreter/BUILD.gn`
Builds `ClangReplInterpreterTests`. Important config includes `CLANG_INTERPRETER_PLATFORM_CANNOT_CREATE_LLJIT` and non-mac/non-win `-rdynamic` to support plugins. Integration role is the main interpreter test suite; risk is strong platform/JIT variability.
