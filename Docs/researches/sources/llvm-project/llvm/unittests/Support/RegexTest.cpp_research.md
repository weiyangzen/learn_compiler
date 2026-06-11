# Research: sources/llvm-project/llvm/unittests/Support/RegexTest.cpp

Source group: `group-007260-32ae7a2e07aa`
Grouped report: `Docs/researches/groups/group-007260-32ae7a2e07aa_research.md`

## `sources/llvm-project/llvm/unittests/Support/RegexTest.cpp`
- Purpose: broad functional coverage for LLVM’s regex wrapper: matching, capture groups, backreferences, substitution, literal detection, escaping, validation, move semantics, and edge cases involving NUL bytes and invalid patterns.
- Important symbols/config: `Regex::match`, `sub`, `isLiteralERE`, `escape`, `isValid`; tests store captures in `SmallVector<StringRef, N>`.
- Dependencies: `llvm/Support/Regex.h`, `SmallVector`, gtest.
- Integration role: defines user-visible regex semantics for LLVM utilities, including notable divergences from other engines such as “empty pattern matches nothing”.
- Risks: behavior depends on LLVM’s regex engine specifics, especially backreference syntax and replacement parsing; callers expecting PCRE-like behavior could be surprised.
- Study notes: substitution tests double as documentation for replacement escaping and error strings. The oss-fuzz regression test highlights parser hardening against malformed/NUL-containing inputs.
