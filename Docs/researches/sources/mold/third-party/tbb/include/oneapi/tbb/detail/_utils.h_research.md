# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_utils.h

Source group: `group-007402-b59e3bed9d39`
Grouped report: `Docs/researches/groups/group-007402-b59e3bed9d39_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_utils.h`
- Purpose: runtime utility layer for backoff/spin waiting, pointer/debug helpers, one-time initialization, concept helpers, and an `invoke` shim.
- Important symbols: `max_nfs_size`, `atomic_backoff`, `spin_wait_*`, `timed_spin_wait_until`, `clamp`, `log2`, `reverse_bits`, `is_power_of_two`, poisoning/assert helpers, `do_once_state`, `atomic_do_once`, concept helpers like `relaxed_convertible_to`/`adaptive_same_as`, and `delegate_base`/`delegated_function`.
- Dependencies/integration: depends on `_machine.h` for low-level operations and is a foundational dependency for many other files here.
- Configuration: several debug-only behaviors hide behind `TBB_USE_ASSERT`; concept/comparison helpers depend on C++20 feature macros.
- Risks/study notes: `atomic_do_once` is subtle and central for lazy initialization correctness. Debug poisoning helpers disappear in release builds, so they aid diagnosis but do not enforce safety.
