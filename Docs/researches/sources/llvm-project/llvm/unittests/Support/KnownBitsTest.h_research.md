# Research: sources/llvm-project/llvm/unittests/Support/KnownBitsTest.h

Source group: `group-007258-55bc7296aef9`
Grouped report: `Docs/researches/groups/group-007258-55bc7296aef9_research.md`

## `sources/llvm-project/llvm/unittests/Support/KnownBitsTest.h`
- Purpose: shared exhaustive-enumeration helpers for `KnownBits`-related test suites.
- Important symbols: `ForeachKnownBits(Bits, Fn)` enumerates all `Zero`/`One` masks; `ForeachNumInKnownBits(Known, Fn)` enumerates concrete `APInt` values satisfying a `KnownBits` constraint.
- Dependencies: `llvm/Support/KnownBits.h`.
- Integration role: provides the brute-force oracle scaffolding that makes `KnownBitsTest.cpp` practical and precise.
- Risks/study notes: implementation asserts `Bits < 32` and uses `1u << Bits`, so it is deliberately only for small exhaustive spaces.
