# Research: sources/lttng-tools/src/common/waiter.hpp

Source group: `group-007338-5d612378cd2a`
Grouped report: `Docs/researches/groups/group-007338-5d612378cd2a_research.md`

## `sources/lttng-tools/src/common/waiter.hpp`
- Purpose: class declarations for the waiter/waker/wait_queue synchronization abstraction.
- Important symbols/configuration: `waker` wraps a reference to the waiter state; `waiter` embeds a `cds_wfs_node` and non-copyable state word; `wait_queue` owns a URCU wait-free stack and offers `add()`/`wake_all()`.
- Dependencies: URCU wfstack and local macros; exposed as C++ classes under `lttng::synchro`.
- Integration role: public interface for the synchronization implementation in `waiter.cpp`.
- Risks: the API does not enforce correct lifetime/arming usage at type level; callers must honor the documented pattern of arming before sharing and keeping waiter storage alive until teardown completes.
- Study notes: header comments explicitly say this is adapted from userspace-rcu `urcu-wait.h`, which helps frame its concurrency model.
