# Research: sources/llvm-project/llvm/unittests/Support/UnicodeTest.cpp

Source group: `group-007261-6340bf4fa552`
Grouped report: `Docs/researches/groups/group-007261-6340bf4fa552_research.md`

## `sources/llvm-project/llvm/unittests/Support/UnicodeTest.cpp`
- Purpose: broad functional test suite for Unicode support helpers: display width, printability, Unicode-name lookup, loose name matching, and nearest-name suggestion.
- Important symbols: `columnWidthUTF8`, `isPrintable`, `nameToCodepointStrict`, `nameToCodepointLooseMatching`, `nearestMatchesForCodepointName`, `MatchForCodepointName`, and `ConvertUTF8toUTF32`.
- Coverage highlights: ASCII/control handling, combining marks, East Asian wide characters, emoji, invalid UTF-8 rejection, strict vs loose name normalization rules, aliases/corrections/alternate names, generated-name families (CJK, Tangut, Hangul, etc.), and edit-distance ranking for fuzzy suggestions.
- Dependencies: `Unicode.h`, `StringExtras`, `edit_distance`, `ConvertUTF.h`, `gtest`, `gmock`.
- Integration role: this file is close to a specification for Unicode-facing helper behavior used in diagnostics, terminal formatting, and name-based lookup utilities.
- Risks/study notes: expectations encode specific Unicode-version data, including comments for Unicode 15.0 through 18.0 additions, so upstream data-table updates can legitimately require test changes; width logic distinguishes invalid input (`-2`) from non-printable-but-valid input (`-1`), which is easy to misuse if callers collapse errors.
