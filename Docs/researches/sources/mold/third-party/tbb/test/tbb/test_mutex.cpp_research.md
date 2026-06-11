# Research: sources/mold/third-party/tbb/test/tbb/test_mutex.cpp

Source group: `group-007420-3c4cd612cfbb`
Grouped report: `Docs/researches/groups/group-007420-3c4cd612cfbb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_mutex.cpp`
- Purpose/coverage: top-level mutex test driver for TBB mutex families, including native-thread correctness, RW upgrade/downgrade, `scoped_lock::is_writer`, C++20 lockability concepts, and TSX transaction-attempt checks for speculative mutexes when supported.
- Key symbols/integration/risk notes: `have_TSX`, `AddOne_CheckTransaction`, `TestTransaction`, and `TEST_CASE`s dispatch into helpers from `test_mutex.h`; depends on many mutex headers plus low-level `_utils.h`/`_machine.h` and compiler/OS feature macros. Risks include platform-specific TSX detection/asm breakage, speculative mutex silently not attempting transactions, and API drift between legacy `tbb::` and `oneapi::tbb::` mutex types.
