# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/RegisterValue.cpp

Source group: `group-007202-92c7caf17c50`
Grouped report: `Docs/researches/groups/group-007202-92c7caf17c50_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/RegisterValue.cpp`
- Purpose: materializes predefined floating-point test values and returns their bit patterns.
- Important symbols:
  - `getFloatValue()`
  - `bitcastFloatValue()`
- Dependencies: `APFloat`, `APInt`.
- Integration role: helper for register-initialization scenarios where exegesis wants well-known FP edge values.
- Risks: only handles the enumerated predefined values; callers must choose matching `fltSemantics`.
