# Research: sources/mold/third-party/tbb/test/tbb/test_mutex.h

Source group: `group-007420-3c4cd612cfbb`
Grouped report: `Docs/researches/groups/group-007420-3c4cd612cfbb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_mutex.h`
- Purpose/coverage: reusable native-thread mutex harness implementing simple counter tests, RW invariant tests with upgrade/downgrade paths, work distribution across threads, and `TestIsWriter` validation including a `null_rw_mutex` specialization.
- Key symbols/integration/risk notes: `test_with_native_threads::Counter`, `Invariant`, `Work`, `test_basic`, `test_rw_basic`, and `TestIsWriter`; depends on `utils::NativeParallelFor`, concurrency-range helpers, and `common/rwm_upgrade_downgrade.h`. Main risks are incorrect lock state transitions, failed invariant preservation during upgrade/downgrade, and special-case semantics for no-op mutexes differing from real RW locks.
