# Research: sources/llvm-project/llvm/unittests/Transforms/Instrumentation/CMakeLists.txt

Source group: `group-007268-f58f5881dc01`
Grouped report: `Docs/researches/groups/group-007268-f58f5881dc01_research.md`

## `sources/llvm-project/llvm/unittests/Transforms/Instrumentation/CMakeLists.txt`
Purpose: defines the instrumentation unittest target.

Important configuration: links `Analysis`, `AsmParser`, `Core`, `Instrumentation`, `Passes`, `ProfileData`, and `Support`; builds `InstrumentationTests` from `MemProfUseTest.cpp` and `PGOInstrumentationTest.cpp`; links `LLVMTestingSupport`.

Dependencies/integration: this is the build glue for instrumentation/profile-related tests, especially ones that need pass infrastructure and profile-data libraries.

Risks/study notes: profile-related tests often add dependencies on `ProfileData`; this file already reflects that. Any new instrumentation test that touches other subsystems may need extra link components here.
