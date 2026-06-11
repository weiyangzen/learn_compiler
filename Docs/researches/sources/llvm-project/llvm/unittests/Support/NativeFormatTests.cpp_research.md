# Research: sources/llvm-project/llvm/unittests/Support/NativeFormatTests.cpp

Source group: `group-007259-7177b81ed032`
Grouped report: `Docs/researches/groups/group-007259-7177b81ed032_research.md`

## `sources/llvm-project/llvm/unittests/Support/NativeFormatTests.cpp`
- Purpose: validates `NativeFormatting` helpers for integer, hex, and floating-point text output.
- Important symbols/configuration: helper overloads around `write_integer`, `write_hex`, `write_double`; enums `IntegerStyle`, `HexPrintStyle`, `FloatStyle`; optional width/precision arguments.
- Dependencies: `llvm/Support/NativeFormatting.h`, `raw_ostream.h`, `gtest`.
- Integration role: fixes user-visible formatting semantics for diagnostics, textual dumps, and tooling output.
- Risks: exact-string tests are sensitive to formatting policy shifts; NaN/INF spellings are part of the observable contract; one TODO notes prefixed-hex width currently counts the prefix, implying known legacy behavior.
- Study notes: default fixed float precision is asserted as 2, while exponent style uses a 6-digit mantissa format.
