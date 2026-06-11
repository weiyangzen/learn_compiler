# Research: sources/mold/third-party/tbb/examples/parallel_pipeline/square/square.cpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_pipeline/square/square.cpp`
- Purpose: Demonstrates a 3-stage oneTBB pipeline that reads text integers, squares them, and writes output.
- Key symbols: `TextSlice`, `MyInputFunc`, `MyTransformFunc`, `MyOutputFunc`, `run_pipeline`, globals `MAX_CHAR_PER_INPUT_SLICE`, `InputFileName`, `OutputFileName`, `next_slice`.
- Dependencies/integration: Uses `oneapi::tbb::parallel_pipeline`, `make_filter`, `tbb_allocator`, and shared CLI/thread utilities.
- Risks/study notes: `next_slice` is a global handoff between serial input invocations; transform assumes decimal nonnegative text and uses `long` multiplication without explicit overflow checks beyond a comment; serial input/output filters preserve ordering.
