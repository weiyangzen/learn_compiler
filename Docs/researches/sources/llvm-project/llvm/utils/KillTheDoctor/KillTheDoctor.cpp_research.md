# Research: sources/llvm-project/llvm/utils/KillTheDoctor/KillTheDoctor.cpp

Source group: `group-007273-61e102f40701`
Grouped report: `Docs/researches/groups/group-007273-61e102f40701_research.md`

## `sources/llvm-project/llvm/utils/KillTheDoctor/KillTheDoctor.cpp`
- Purpose: Windows-only launcher/debugger wrapper that runs a child process under `DEBUG_PROCESS`, kills it on unhandled exceptions, and optionally kills it if `user32.dll` is loaded to suppress modal assert dialogs/Dr. Watson interference in tests.
- Important symbols/configuration: command-line options `ProgramToRun`, `Argv`, `-x`, `-t`, `--no-user32`. RAII wrappers `ScopedHandle` and handle traits (`CommonHandle`, `FileMappingHandle`, `MappedViewOfFileHandle`) manage Win32 handles. Helper functions `FindProgram`, `GetFileNameFromHandle`, `ExceptionCodeToString`.
- Main control flow: `main()` resolves the executable using Windows PATH/PATHEXT semantics, spawns it with inherited “no message box” error mode, then processes debug events in a loop. `CREATE_PROCESS_DEBUG_EVENT` records process handles, `LOAD_DLL_DEBUG_EVENT` inspects DLL names, `EXCEPTION_DEBUG_EVENT` distinguishes first-chance from unhandled exceptions, and `EXIT_PROCESS_DEBUG_EVENT` returns the original child’s exit code.
- Dependencies/integration: uses LLVM support only for CLI, printing, path handling, shutdown/stack-trace helpers, and Windows error mapping; all process supervision is raw Win32 (`CreateProcessA`, `WaitForDebugEvent`, `ContinueDebugEvent`, `TerminateProcess`, `GetProcessTimes`, `psapi` APIs).
- Risks/study notes: `Timeout` is enforced from kernel+user CPU time, not wall clock, so long-blocked processes may evade timeout. `ScopedHandle::operator=` appears logically wrong: it calls `Destruct` only when the current handle is invalid (`if (!isValid)`), likely intended to be `if (isValid)`. `NoUser32` is heuristic and may kill legitimate GUI-loading programs. `FindProgram` assumes `PATHEXT` is present and lowercases extensions manually.
