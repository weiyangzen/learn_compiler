# Research: sources/lttng-tools/src/common/pthread-lock.hpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/pthread-lock.hpp`
- Purpose: bridges raw `pthread_mutex_t` into a minimal C++ Mutex/lock-guard interface for transitional code.
- Important symbols: `lttng::pthread::details::mutex` and `lttng::pthread::lock_guard`.
- Dependencies: `common/exception.hpp`, `<mutex>`, `<pthread.h>`.
- Integration role: lets C++ code use RAII locking against existing pthread mutex fields without rewriting those data structures to `std::mutex`.
- Risks/study notes: `unlock()` aborts instead of throwing because it is used from destructors; `try_lock()` checks `errno` instead of the `pthread_mutex_trylock()` return code, which is a correctness risk because pthread APIs return error numbers directly.
