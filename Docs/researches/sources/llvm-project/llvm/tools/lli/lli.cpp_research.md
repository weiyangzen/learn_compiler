# Research: sources/llvm-project/llvm/tools/lli/lli.cpp

Source group: `group-007197-769ccc9c4249`
Grouped report: `Docs/researches/groups/group-007197-769ccc9c4249_research.md`

## `sources/llvm-project/llvm/tools/lli/lli.cpp`
`lli` is a multi-mode execution driver: interpreter, legacy `ExecutionEngine`/MCJIT, and ORC/LLLazyJIT. Major symbols include the rich CLI (`-jit-kind`, `-jit-linker`, `-remote-mcjit`, `-extra-module/object/archive`, cache/debug/platform flags), `LLIObjectCache`, `runOrcJIT`, `launchRemote`, and Mingw/Cygwin workarounds (`__main`, `__chkstk` export). Dependencies span IR loading, dynamic libraries, ExecutionEngine/MCJIT, ORC JIT layers, remote EPC transport, and JIT event listeners; risks are backend-specific behavior drift, partial remote support (no argv/envp/static ctors for remote MCJIT), lots of platform conditionals, and mixed old/new infrastructure in one tool.
