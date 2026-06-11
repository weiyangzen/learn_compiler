# Research: sources/perfetto/src/tracing/test/aligned_buffer_test.h

Source group: `group-007559-7742fb135689`
Grouped report: `Docs/researches/groups/group-007559-7742fb135689_research.md`

## `sources/perfetto/src/tracing/test/aligned_buffer_test.h`
Declares a reusable parameterized GoogleTest base class for tests needing aligned shared-memory buffers.

Important symbols:
- `class AlignedBufferTest : public ::testing::TestWithParam<size_t>`.
- `static constexpr size_t kNumPages = 14;`
- Accessors:
  - `uint8_t* buf()` and `const uint8_t* buf() const`
  - `size_t buf_size() const`
  - `size_t page_size() const`
- Private fields:
  - `size_t page_size_`
  - `std::unique_ptr<TestSharedMemory> buf_`

Dependencies and integration:
- Uses `TestSharedMemory` from `src/tracing/test/test_shared_memory.h`.
- Uses `gtest` parameterization to vary page size across derived tests.
- Includes `perfetto/ext/base/utils.h`, though no visible symbol from it is used in this header snippet.

Risks:
- `buf()` assumes `SetUp()` has populated `buf_`; misuse before setup would dereference null.
- Buffer mutability is exposed directly as raw pointers, so derived tests can freely overwrite memory without guardrails.
- The choice of `kNumPages = 14` is fixed here and may implicitly shape test sizes/performance.

Study notes:
- The comment explains the design shortcut: `TestSharedMemory` is reused not for IPC semantics but because it already provides zeroed, page-aligned storage.
- This is infrastructure code; the interesting behavior lives in derived tests not shown here.
