# Research: sources/perfetto/ui/src/test/glinfo.test.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/test/glinfo.test.ts`
- Purpose: diagnostic Playwright test that logs WebGL capability information rather than asserting behavior.
- Important symbols: in-page collection of WebGL1/WebGL2 support, renderer/vendor/version/capability limits, shader precision, supported extensions.
- Integration role: quick environment introspection for rendering/test infrastructure issues.
- Risk/study note: not a true pass/fail functional test beyond “can execute JS and log info”; its value is operational debugging.
