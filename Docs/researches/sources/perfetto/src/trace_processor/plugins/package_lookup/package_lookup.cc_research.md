# Research: sources/perfetto/src/trace_processor/plugins/package_lookup/package_lookup.cc

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/package_lookup/package_lookup.cc`
Implements `package_lookup(uid)` by first normalizing to `pkgid = uid % 100000`, then resolving installed app packages from `package_list`, falling back to hardcoded Android system UID names via `ResolveSystemPackage`, else returning `uid=<n>`. The package-table path ranks matches to prefer `com.google.android.gms`, de-prefer `com.android.providers.*`, and otherwise take the best seen package. Dependencies include `NullTermStringView`, generated storage tables/cursors, string helpers, and SQLite bindings. Integration role: user-facing labeling helper for profiler/process data. Risks/study notes: lookup for app UIDs is linear over matching cursor results and header TODO notes the uid column is not indexed.
