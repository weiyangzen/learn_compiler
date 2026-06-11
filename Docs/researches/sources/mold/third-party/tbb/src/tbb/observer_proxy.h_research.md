# Research: sources/mold/third-party/tbb/src/tbb/observer_proxy.h

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/observer_proxy.h`
- Purpose: declarations for observer proxy/list structures used by scheduler-observer support.
- Important symbols: `observer_list`, `observer_proxy`, `notify_entry_observers`, `notify_exit_observers`, `remove_ref_fast`.
- Dependencies: `_config.h`, `_aligned_space.h`, public `task_scheduler_observer.h`, `spin_rw_mutex.h`.
- Integration role: defines the reader/writer-locked intrusive list model that `observer_proxy.cpp` implements.
- Risks: `observer_proxy::my_prev` comment says head points to last item, but implementation uses `nullptr` for head predecessor; readers should trust code paths over comments here.
