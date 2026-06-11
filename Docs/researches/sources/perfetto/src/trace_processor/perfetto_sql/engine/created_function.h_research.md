# Research: sources/perfetto/src/trace_processor/perfetto_sql/engine/created_function.h

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/engine/created_function.h`
- Purpose: declares the `CreatedFunction` SQLite-function adapter used by the Perfetto SQL engine.
- Important symbols: `CreatedFunction : sqlite::Function<CreatedFunction>`, `UserData = Destructible`, lifecycle hooks `MakeContext`, `IsValid`, `Reset`, `Prepare`, `EnableMemoization`, and `Step`.
- Dependencies/integration: bridges parser-level function definitions (`FunctionPrototype`, `SqlSource`, `sql_argument::Type`) to SQLite runtime registration.
- Risks/study notes: header exposes the lifecycle contract but leaves all behavior in `.cc`; `kArgCount = -1` means vararg acceptance is enforced manually at runtime.
