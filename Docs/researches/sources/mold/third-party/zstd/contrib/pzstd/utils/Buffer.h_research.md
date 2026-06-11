# Research: sources/mold/third-party/zstd/contrib/pzstd/utils/Buffer.h

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/pzstd/utils/Buffer.h`
- Purpose: shared-ownership byte buffer abstraction supporting zero-copy slicing for pipeline stages.
- Important symbols/deps: `Buffer` wraps `std::shared_ptr<unsigned char>` plus `MutableByteRange`; methods `splitAt()`, `advance()`, `subtract()`, `range()`, `data()`, `size()`.
- Risks/study notes: split buffers alias the same underlying storage, so callers must respect lifetime and mutation semantics. It is central to avoiding extra copies in the pzstd queue pipeline.
