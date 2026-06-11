# Research: sources/llvm-project/llvm/tools/llvm-jitlistener/llvm-jitlistener.cpp

Source group: `group-007204-6ce0ed8049da`
Grouped report: `Docs/researches/groups/group-007204-6ce0ed8049da_research.md`

## `sources/llvm-project/llvm/tools/llvm-jitlistener/llvm-jitlistener.cpp`
Purpose: lit-test utility that registers an Intel JIT event listener, JIT-compiles one input module, and prints load/unload/source-line notifications. Important symbols are callback functions `NotifyEvent`, `ittNotifyInfo`, `IsProfilingActive`, `GetNewMethodID`, and `JitEventListenerTest::InitEE/ProcessInput`; dependencies include the private `IntelJITEventsWrapper`, MCJIT, `SectionMemoryManager`, LLVM IR parsing, and host triple utilities. Integration role: verifies listener callbacks and debug metadata reporting paths; risks are use of a private relative include, limited error recovery (`InitEE` prints and returns but later code still assumes `TheJIT`), and Windows forcing ELF object format as a testing workaround.
