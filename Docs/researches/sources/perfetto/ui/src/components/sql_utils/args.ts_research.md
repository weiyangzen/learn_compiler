# Research: sources/perfetto/ui/src/components/sql_utils/args.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/sql_utils/args.ts`
- Purpose: typed helpers for parsing JSON arg sets from trace processor.
- Important symbols: `ArgValue`, recursive `Args`/`ArgsDict`, `parseArgs()`, `getArgs()`.
- Dependencies/integration: relies on `__intrinsic_arg_set_to_json(...)` and `parseJsonWithBigints()`.
- Risks/study notes: no schema validation beyond JSON parsing; missing/null arg sets normalize to `{}`.
