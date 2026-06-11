# Research: sources/llvm-project/llvm/tools/llvm-jitlink/llvm-jitlink.cpp

Source group: `group-007204-6ce0ed8049da`
Grouped report: `Docs/researches/groups/group-007204-6ce0ed8049da_research.md`

## `sources/llvm-project/llvm/tools/llvm-jitlink/llvm-jitlink.cpp`
Purpose: main `llvm-jitlink` CLI, test harness, symbolicator, remote-execution launcher, and ORC/JITLink session orchestrator. Important symbols are the large option set, `Session::Create`/constructor helpers, memory-manager creation helpers, object/library loading (`addObjects`, `addLibraries`, `addAliases`, `addSectCreates`), check execution, entrypoint resolution, execution paths, and replay/statistics logic; dependencies span ORC execution session/process control, JITLink memory managers, object loaders, disassemblers, platform plugins, TextAPI, and runtime-dyld checker support. Integration role: this is the central orchestration layer for loading objects/libraries into JITDylibs, configuring link passes, optionally executing code, and supporting verification/testing workflows; major risks are sheer statefulness/global options, many platform-specific branches, multiple direct `ExitOnErr`/`exit` error paths mixed with `Error`, and subtle concurrency/ordering behavior around lazy linking, harness promotion, and `ActiveLinks` tracking.
