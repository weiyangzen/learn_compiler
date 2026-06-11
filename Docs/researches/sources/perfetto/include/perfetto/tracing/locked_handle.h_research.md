# Research: sources/perfetto/include/perfetto/tracing/locked_handle.h

Source group: `group-007466-c6b128985337`
Grouped report: `Docs/researches/groups/group-007466-c6b128985337_research.md`

## `sources/perfetto/include/perfetto/tracing/locked_handle.h`
- Purpose: small RAII wrapper returning a locked pointer/reference to a data source or interceptor session.
- Important symbols: `LockedHandle<T>`, move support, `valid()`, `operator bool`, `operator->`, `operator*`.
- Dependencies/integration: used by `GetDataSourceLocked()`/`GetInterceptorLocked()` patterns with `std::recursive_mutex`.
- Risks/study notes: the header uses `assert(valid())` but does not include `<cassert>` here, so it relies on transitive includes. Handle lifetime is the lock lifetime.
