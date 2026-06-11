# Research: sources/llvm-project/llvm/unittests/Support/Format.cpp

Source group: `group-007258-55bc7296aef9`
Grouped report: `Docs/researches/groups/group-007258-55bc7296aef9_research.md`

## `sources/llvm-project/llvm/unittests/Support/Format.cpp`
- Purpose: tests `llvm::format` handling of C string arrays/pointers and the internal type-decay rule for char arrays.
- Important symbols: helper `printToString`, trait probe `checkDecayTypeEq`, `detail::decay_if_c_char_array_t`.
- Dependencies: `llvm/Support/Format.h`, `gtest`.
- Integration role: protects the old `format()` API from subtle template decay regressions when passed literals, mutable arrays, const arrays, or pointers.
- Risks/study notes: the test explicitly distinguishes `char[]` decay from `wchar_t[]`, so the specialization is intentionally narrow.
