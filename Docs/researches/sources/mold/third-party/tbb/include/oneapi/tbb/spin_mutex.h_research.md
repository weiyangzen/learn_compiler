# Research: sources/mold/third-party/tbb/include/oneapi/tbb/spin_mutex.h

Source group: `group-007404-e30d4d032a59`
Grouped report: `Docs/researches/groups/group-007404-e30d4d032a59_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/spin_mutex.h`
Implements a minimal unfair spin mutex over `std::atomic<bool>`. Important symbols are `spin_mutex`, `scoped_lock` alias, and `speculative_spin_mutex` typedef that switches to RTM-backed mutex if TSX intrinsics are available. Depends on mutex/scoped-lock helpers, `atomic_backoff`, profiling, and `_rtm_mutex.h`. Integration role: lowest-overhead mutex for very short critical sections. Risks/study notes: no fairness or sleeping path; misuse on long critical sections will waste CPU and hurt scaling.
