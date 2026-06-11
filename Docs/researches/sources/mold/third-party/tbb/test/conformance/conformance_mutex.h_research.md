# Research: sources/mold/third-party/tbb/test/conformance/conformance_mutex.h

Source group: `group-007416-51a2e5cb0ac2`
Grouped report: `Docs/researches/groups/group-007416-51a2e5cb0ac2_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_mutex.h`
Purpose: reusable conformance helpers for TBB-style mutexes, including plain mutex, reader-writer mutex, null mutexes, and ISO-style adapters. Important symbols are `GeneralTest`, `TestTryAcquire`, `TestReaderWriterLock`, `TestRWStateMultipleChange`, `TBB_MutexFromISO_Mutex`, plus null-specific helpers `TestNullMutex`/`TestNullRWMutex`; behavior depends on `M::scoped_lock`, `M::is_rw_mutex`, and `M::is_recursive_mutex`.
Dependencies/integration: built on `common/test.h`, `common/utils.h`, `utils::NativeParallelFor`, `oneapi::tbb::parallel_for`, and `null_mutex`/`null_rw_mutex`; this header is intended to be included by concrete mutex test files such as preview/adaptive mutex tests. Risks/study notes: stress checks intentionally disable correctness for null mutexes, upgrade/downgrade tests accept implementations that reacquire rather than atomically convert, and the ISO adapter’s `upgrade_to_writer`/`downgrade_to_reader` always return `false` after lock mode changes, encoding “lock was reacquired” semantics rather than true atomic conversion.
