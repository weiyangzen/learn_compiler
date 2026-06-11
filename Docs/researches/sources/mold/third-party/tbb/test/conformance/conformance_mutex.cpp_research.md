# Research: sources/mold/third-party/tbb/test/conformance/conformance_mutex.cpp

Source group: `group-007415-132c0bac2a82`
Grouped report: `Docs/researches/groups/group-007415-132c0bac2a82_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_mutex.cpp`
- Purpose: umbrella conformance suite for oneTBB mutex types, covering basic lockable/shared-lockable behavior, try-acquire paths, reader/writer state transitions, null-mutex semantics, speculative mutex variants, and ISO-wrapper compatibility.
- Important symbols/config: all actual logic is delegated through `conformance_mutex.h` helpers such as `GeneralTest`, `TestTryAcquire`, `TestReaderWriterLock`, `TestRWStateMultipleChange`, `TestNullMutex`, and ISO adapter `TBB_MutexFromISO_Mutex`; speculative mutex coverage is disabled under ThreadSanitizer.
- Dependencies/integration: includes the concrete mutex headers (`spin_mutex`, `mutex`, `rw_mutex`, `queuing_*`, `null_*`) and shared mutex test infrastructure from `conformance_mutex.h`; it is the top-level matrix that binds each mutex implementation to the same behavioral contract.
- Risks/study notes: this file itself contains little bespoke logic, so failures likely originate in shared helper expectations or mutex-specific implementations; sanitizer gating for speculative locks is significant because those paths intentionally avoid race-detector-hostile transaction semantics.
