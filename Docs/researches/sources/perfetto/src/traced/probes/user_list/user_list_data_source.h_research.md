# Research: sources/perfetto/src/traced/probes/user_list/user_list_data_source.h

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/traced/probes/user_list/user_list_data_source.h`
- Purpose: declares the user-list probe and free parsing helpers.
- Important symbols: `User` struct (`type`, `uid`); `ParseUserListStream`; `ReadUserListLine`; `UserListDataSource` with `user_type_filter_` and `writer_`.
- Dependencies: `DataSourceConfig`, Android user list config/trace pbzero headers, `ScopedFstream`, `ProbesDataSource`.
- Integration role: exposes both lifecycle hooks and pure parsing helpers so parsing can be unit-tested without full traced infrastructure.
- Risks: `std::set` is chosen for tiny filter size; good for simplicity, but preserves only membership semantics, not config order.
