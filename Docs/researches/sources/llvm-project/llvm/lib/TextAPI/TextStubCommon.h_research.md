# Research: sources/llvm-project/llvm/lib/TextAPI/TextStubCommon.h

Source group: `group-006641-4eeb1a50cde8`
Grouped report: `Docs/researches/groups/group-006641-4eeb1a50cde8_research.md`

## `sources/llvm-project/llvm/lib/TextAPI/TextStubCommon.h`
- Purpose: declarations and type aliases shared by YAML and JSON text stub implementations.
- Important symbols: `using UUID = std::pair<llvm::MachO::Target, std::string>;`, `enum TBDFlags`, strong typedefs `FlowStringRef` and `SwiftVersion`, forward declarations for JSON v5 helpers.
- Dependencies: LLVM YAML trait macros, TextAPI model headers (`Architecture.h`, `InterfaceFile.h`, `Platform.h`, `Target.h`).
- Integration role: common ABI surface between `TextStub.cpp` and `TextStubV5.cpp`; defines the flag vocabulary reused in both YAML and JSON serializers.
- Risks: `TBDFlags` includes values like `InstallAPI` and `SimulatorSupport`, but not every format path serializes/consumes every flag consistently; `UUID` is kept for backwards parsing compatibility but is documented as ignored.
- Study notes: treat this as the schema support header. It tells you which primitive types the serializers specialize and which flags are supposed to round-trip.
