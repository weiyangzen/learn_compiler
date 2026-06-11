# Research: sources/mold/third-party/zstd/lib/common/bitstream.h

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/lib/common/bitstream.h`
- Purpose/role: inline implementation of FSE/HUF reverse-direction bitstream encoding/decoding. Key types are `BIT_CStream_t` and `BIT_DStream_t`; major APIs are `BIT_initCStream()`, `BIT_addBits()`, `BIT_flushBits()`, `BIT_closeCStream()`, `BIT_initDStream()`, `BIT_readBits()`, and `BIT_reloadDStream()`.
- Risks/study notes: this code is performance-critical and intentionally split into safe and unsafe variants (`Fast` functions) with strict preconditions around bit counts and buffer state. End-mark handling, partial-buffer reload logic, and reverse-order semantics are the main study points because higher-level FSE/HUF logic depends on them exactly.
