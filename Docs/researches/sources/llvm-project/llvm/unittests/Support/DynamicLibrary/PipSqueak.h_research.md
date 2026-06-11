# Research: sources/llvm-project/llvm/unittests/Support/DynamicLibrary/PipSqueak.h

Source group: `group-007257-9f79d890e3c4`
Grouped report: `Docs/researches/groups/group-007257-9f79d890e3c4_research.md`

## `sources/llvm-project/llvm/unittests/Support/DynamicLibrary/PipSqueak.h`
- Purpose: shared ABI header for the dynamic-library tests.
- Important symbols/configuration: platform-specific `PIPSQUEAK_EXPORT` macro (`__declspec(dllexport)` on Windows/Cygwin, default visibility on z/OS MVS, empty elsewhere) and `extern "C" PIPSQUEAK_EXPORT const char *TestA();`.
- Dependencies/integration: wraps `<string>` with MSVC warning suppression; consumed by both executable and module sources to keep symbol signatures/export attributes identical.
- Risks/study notes: export decoration is part of what the tests are exercising; incorrect visibility here will show up as runtime symbol lookup failures rather than compile errors.
