# Research: sources/llvm-project/llvm/unittests/ADT/APSIntTest.cpp

Source group: `group-007221-9c686df84110`
Grouped report: `Docs/researches/groups/group-007221-9c686df84110_research.md`

## `sources/llvm-project/llvm/unittests/ADT/APSIntTest.cpp`
- Purpose: unit tests for `llvm::APSInt`, the signedness-carrying wrapper around `APInt`.
- Important symbols: `MoveTest`, `get`, `getUnsigned`, `isRepresentableByInt64`, `getExtValue`, `tryExtValue`, `compareValues`, string construction, signed/unsigned high-bit classification, and debug-only bad-string death tests.
- Dependencies: `llvm/ADT/APSInt.h` and `gtest`; behavior is layered directly on `APInt`.
- Integration role: specifies how `APSInt` preserves or changes signedness during copy/move, string parsing, numeric extraction, and cross-signed comparison where width and signedness differ.
- Risks: mixed-sign comparison is easy to get wrong; this file explicitly treats signedness as part of the value model, not just presentation. `getExtValue`/`tryExtValue` tests also highlight truncation/representability boundaries.
- Study notes: `compareValues` is the most important section if researching semantic differences from plain `APInt`; `SignedHighBit` vs `UnsignedHighBit` shows how identical bit patterns are interpreted differently.
