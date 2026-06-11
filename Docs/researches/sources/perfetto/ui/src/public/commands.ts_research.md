# Research: sources/perfetto/ui/src/public/commands.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/commands.ts`
- Purpose: public command system API.
- Important symbols: `Command`, `CommandManager`, command fields `id`, `name`, `callback`, `defaultHotkey`, `source`.
- Integration role: used by plugins to register palette/sidebar/shortcut actions and by the app to invoke them.
- Risk/study note: `callback` and `runCommand` are loosely typed with `unknown[]`, trading flexibility for type safety.
