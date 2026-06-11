# Research: sources/mold/third-party/tbb/src/tbb/rtm_mutex.cpp

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/rtm_mutex.cpp`
- Purpose: speculative mutex using hardware transactional memory (RTM) with fallback to a real lock.
- Important symbols/config: `rtm_mutex_impl::{acquire,try_acquire,release}`, `retry_threshold = 10`, transaction helpers from `_rtm_mutex.h` (`begin_transaction`, `abort_transaction`, `end_transaction`, flags like `speculation_retry`), and `governor::speculation_enabled()`.
- Dependencies/integration/risk: depends on RTM intrinsics abstraction, governor policy, and underlying real mutex inside `d1::rtm_mutex`. Integration is a performance-oriented mutex variant; lock state lives in `m_flag` plus `scoped_lock::m_transaction_state`. Risk: correctness depends on aborting if `m_flag` is seen inside the transaction; speculative path can be disabled or fail frequently, so callers must tolerate fallback behavior.
