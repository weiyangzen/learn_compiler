# Research: sources/perfetto/src/trace_processor/util/sql_modules.h

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/sql_modules.h`
Purpose: small utility/header-only helpers for mapping filesystem-style SQL module paths into Perfetto include/package identifiers.

Important symbols/configuration: `NameToPackage` maps a name to a vector of `(package, module)` pairs. `RegisteredPackage` stores `modules` as `FlatHashMap<std::string, std::string_view>` and explicitly requires bodies to outlive all database connections. Helpers: `ReplaceSlashWithDot`, `GetIncludeKey`, `GetPackageName`, `IsPackagePrefixOf`.

Dependencies/integration: uses Perfetto base containers and string helpers. This likely sits between on-disk SQL module packaging and `INCLUDE PERFETTO MODULE` resolution.

Risks/study notes: `GetIncludeKey` strips everything after the last `.` and rewrites `/` to `.`, so filenames with multiple dots collapse to a single logical include key. `RegisteredPackage` is lifetime-sensitive because it stores `string_view`s, not owning strings.
