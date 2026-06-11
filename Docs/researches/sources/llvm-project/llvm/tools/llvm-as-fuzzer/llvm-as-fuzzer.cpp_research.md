# Research: sources/llvm-project/llvm/tools/llvm-as-fuzzer/llvm-as-fuzzer.cpp

Source group: `group-007198-46a883e3b5a9`
Grouped report: `Docs/researches/groups/group-007198-46a883e3b5a9_research.md`

## `sources/llvm-project/llvm/tools/llvm-as-fuzzer/llvm-as-fuzzer.cpp`
Purpose: fuzz harness for assembly parsing and verification. Important symbols: global `jmp_buf JmpBuf`, `MyFatalErrorHandler`, one-time `InstalledHandler`, and `LLVMFuzzerTestOneInput`, which copies input into a null-terminated `MemoryBuffer`, parses assembly, and verifies resulting modules. Dependencies: LLVM assembly parser, verifier, fatal-error handler APIs, and `setjmp`/`longjmp`. Integration role: converts parser/verifier crashes into fuzz findings while treating ordinary parse failures as success cases. Risks/study notes: the fatal handler uses `longjmp`, so locals must exist before `setjmp`; the installed handler is global and sticky for the process; verifier failures deliberately escalate with `report_fatal_error("Broken module")`.
