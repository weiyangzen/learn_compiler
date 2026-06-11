# Research: sources/mold/third-party/zstd/contrib/pzstd/utils/Range.h

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/pzstd/utils/Range.h`
- Purpose: compact range/span-like template copied from Folly, used pervasively for byte/string slices.
- Important symbols/deps: `Range<Iter>`, constructors for iterator pairs, char pointers, and `std::string`; mutation helpers `advance()`, `subtract()`, `subpiece()`; typedefs `ByteRange`, `MutableByteRange`, `StringPiece`.
- Risks/study notes: out-of-range mutations throw `std::out_of_range`, unlike raw-pointer code elsewhere. It is foundational for buffer slicing and custom seekable frame parsing.
