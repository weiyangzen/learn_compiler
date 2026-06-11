# Research: sources/perfetto/ui/src/public/route_schema.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/route_schema.ts`
- Purpose: zod schema for parsing route/query arguments into typed `RouteArgs`.
- Important symbols/config: `ROUTE_SCHEMA`, `argSchema`, permissive `.catchall(argSchema)`, typed fields like `url`, `enablePlugins`, `startupCommands`, `rpc_port`.
- Integration role: core router validation layer; also permits plugin-specific passthrough args.
- Risks: all known fields use `.catch(undefined)`, intentionally tolerating bad values but potentially hiding malformed inputs. Everything beyond strings/booleans is stringly typed at this layer.
