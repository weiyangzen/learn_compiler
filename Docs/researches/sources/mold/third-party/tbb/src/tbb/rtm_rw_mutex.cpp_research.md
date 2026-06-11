# Research: sources/mold/third-party/tbb/src/tbb/rtm_rw_mutex.cpp

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/rtm_rw_mutex.cpp`
- Purpose: RTM-enhanced reader/writer mutex with speculative readers/writers and real `spin_rw_mutex`-style fallback.
- Important symbols/config: `retry_threshold_read/write`, `acquire_writer`, `acquire_reader`, `try_acquire_*`, `upgrade`, `downgrade`, `release`; states distinguish transacting vs real reader/writer. `write_flag` is a second signal used to abort transactional readers when a real writer acquires.
- Dependencies/integration/risk: depends on `_rtm_rw_mutex.h`, governor speculation policy, and the underlying real RW lock state `m_state`. Integration role is a specialized synchronization primitive. Risks are state-machine complexity around upgrade/downgrade and the split between `m_state` and `write_flag`; real writer acquisition intentionally sets `write_flag` after lock acquisition to “shoot down” transactors.
