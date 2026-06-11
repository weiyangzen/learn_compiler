# Research: sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/GISelMITest.h

Source group: `group-007232-0bcfedf41c11`
Grouped report: `Docs/researches/groups/group-007232-0bcfedf41c11_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/GISelMITest.h`
- Purpose: central test harness for GlobalISel unit tests, bundling LLVM init, MIR parsing, dummy-module construction, copy collection, FileCheck helpers, and target-specialized fixtures.
- Key symbols/configuration: `initLLVM()` registers targets/asm parsers/printers and codegen passes; `parseMIR()`, `createDummyModule()`, `getMFFromMMI()`, and `collectCopies()` are test utilities; `GISelMITest::setUp()` builds `TM`, parses MIR, initializes `MachineIRBuilder`, `MachineRegisterInfo`, `RTLIB::RuntimeLibcallsInfo`, and `LibcallLoweringInfo`; `DefineLegalizerInfo` macro creates local `LegalizerInfo` subclasses.
- Dependencies/integration/risks/study notes: this header is the backbone for most `GlobalISel` tests. The heavy use of global `using namespace llvm` / `MIPatternMatch` and static helpers keeps tests terse but makes them sensitive to shared fixture state, especially `Copies` order and MIR stub assumptions.
