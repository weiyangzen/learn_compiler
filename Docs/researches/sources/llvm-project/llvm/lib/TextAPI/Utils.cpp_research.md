# Research: sources/llvm-project/llvm/lib/TextAPI/Utils.cpp

Source group: `group-006641-4eeb1a50cde8`
Grouped report: `Docs/researches/groups/group-006641-4eeb1a50cde8_research.md`

## `sources/llvm-project/llvm/lib/TextAPI/Utils.cpp`
- Purpose: Darwin/TextAPI utility helpers for path handling, visibility classification, glob parsing, alias parsing, and platform filtering.
- Important symbols: `replace_extension`, `shouldSkipSymLink`, `make_relative`, `isPrivateLibrary`, `createRegexFromGlob`, `parseAliasList`, `getPathsForPlatform`.
- Dependencies: LLVM path/filesystem utilities, `Regex`, `TextAPIError`, and `parseSymbol()`/alias-related types from TextAPI headers not shown here.
- Integration role: support code for tooling around stub generation and library classification rather than serialization itself.
- Risks: `make_relative()` computes absolutes into `Src`/`Dst` but then resets `Src` from the original `From`, which may be surprising; `isPrivateLibrary()` encodes Apple path policy with many hard-coded prefixes and could drift if platform conventions change; glob-to-regex treats `**` specially only at path-boundary positions.
- Study notes: `isPrivateLibrary()` is the most policy-heavy function. `parseAliasList()` is straightforward but important if alias files are user-supplied, because malformed lines become `InvalidInputFormat`.
