# Research: sources/llvm-project/llvm/unittests/Support/SuffixTreeTest.cpp

Source group: `group-007261-6340bf4fa552`
Grouped report: `Docs/researches/groups/group-007261-6340bf4fa552_research.md`

## `sources/llvm-project/llvm/unittests/Support/SuffixTreeTest.cpp`
- Purpose: checks `llvm::SuffixTree` repeated-substring discovery over integer sequences, including default behavior and the optional `OutlinerLeafDescendants` mode.
- Important symbols: `SuffixTree`, iterator interface `begin()/end()`, and `SuffixTree::RepeatedSubstring` with `Length` and `StartIndices`.
- Coverage highlights: simple repeated substrings, longer/nested repeats, single-character runs, exclusion of non-matching suffix tails, tandem-repeat non-support, and the difference when `OutlinerLeafDescendants=true` allows smaller repeated substrings to be surfaced.
- Dependencies: `SuffixTree.h`, `gtest`, STL `vector`; tests use integer token streams rather than strings.
- Integration role: documents the behavior expected by consumers such as outlining/deduplication passes that mine repeated sequences from tokenized IR or machine data.
- Risks/study notes: several `FIXME`s explicitly mark known algorithmic gaps; default iteration does not enumerate all repeated substrings, only a selected subset; tandem repeats remain unsupported, so users must not assume full suffix-tree repeat coverage.
