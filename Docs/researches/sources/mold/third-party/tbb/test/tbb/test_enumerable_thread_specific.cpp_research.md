# Research: sources/mold/third-party/tbb/test/tbb/test_enumerable_thread_specific.cpp

Source group: `group-007418-ce7012d2ae30`
Grouped report: `Docs/researches/groups/group-007418-ce7012d2ae30_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_enumerable_thread_specific.cpp`
- **Purpose:** Tests `tbb::enumerable_thread_specific` behavior plus some internal storage/iterator properties used by ETS.
- **Important symbols/config:** `minimalN` is a padded test type with constructor/destructor counters and no assignment. `flogged_ets` is `enumerable_thread_specific<minimalN<line_size>>`. `AlignMask` and `check_alignment()` validate allocator alignment. `VALID_NUMBER_OF_KEYS`, `MinThread`, and `MaxThread` bound stress levels.
- **Core coverage:** `flog_key_creation_and_deletion()` checks per-thread local creation/destruction under repeated `std::thread` runs and `clear()`. `flog_segmented_interator()` and `flog_segmented_iterator_map()` validate `tbb::detail::d1::segmented_iterator` over nested STL containers. `allocate_ets_element_on_stack()` checks alignment of internal `ets_element<T>` on stack and in aggregates. `TestConstructorWithBigType()` covers large-object ETS copy construction with both `cache_aligned_allocator` and `tbb_allocator`.
- **Dependencies:** Public ETS API plus internal headers/namespaces (`oneapi/tbb/detail/_utils.h`, `tbb::detail::d1::segmented_iterator`, `ets_element`, cache-line helpers). Also uses `CheckType` and reporting utilities from test support.
- **Integration role:** Mixes public API verification with white-box ABI/storage checks for ETS internals, especially alignment guarantees and segmented traversal over thread-local container blocks.
- **Risks:** Depends on internal implementation details and allocator behavior. Alignment expectations vary with whether scalable allocation is available (`init_tbb_alloc_mask()`). Some tests are closer to runtime/storage invariants than spec-level API checks.
- **Study notes:** This file is valuable for understanding ETS layout assumptions: no exemplar construction on array creation, one local instance per participating thread, and segmented iteration flattening nested per-thread containers.
