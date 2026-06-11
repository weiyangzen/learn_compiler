# Research: sources/systemtap/testsuite/systemtap.exelib/pthreadprobes.c

Source group: `group-007669-fad796f0189e`
Grouped report: `Docs/researches/groups/group-007669-fad796f0189e_research.md`

## `sources/systemtap/testsuite/systemtap.exelib/pthreadprobes.c`
- Purpose: pthread behavior exerciser for SystemTap tests, covering mutexes, timed mutex lock, rwlocks, condition variables, timed condition wait, and broadcast wakeups.
- Important symbols/configuration: globals `mutex`, `count_mutex`, `rwlock`, `cond`, and `do_output`; helpers `output`, `thread_func`, `wrlock_thread`, `condvar_thread`, `condvar_wait_thread`; `-v` enables verbose progress prints.
- Dependencies: POSIX threads plus `time.h`, `unistd.h`, and `errno.h`; behavior depends on `CLOCK_REALTIME`, `ETIMEDOUT`, and pthread synchronization APIs.
- Integration role: supplies a deterministic-enough userspace target that triggers probeable libpthread events for the testsuite.
- Risks: the condition-variable section is intentionally rough and would be unsafe as production code: `cond` and `count_mutex` are reinitialized without visible destroy/unlock cleanup, some worker threads are not joined before reinitialization, and one rwlock write acquisition is never unlocked before thread exit. Coordination also relies on `sleep()`, so timing can be noisy.
- Study notes: this file is better read as a probe stimulus generator than as a correctness example for pthread usage.
