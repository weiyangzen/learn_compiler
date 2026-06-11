# Research: sources/perfetto/src/traced/probes/ftrace/test/explorer.html

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/ftrace/test/explorer.html`
Purpose: dual-purpose shell script plus HTML/JS tool for browsing and diffing tracefs format files across test fixture directories. The bash preamble opens a local web server, while the embedded app uses Mithril and `diff` to lazily fetch directory listings and render per-event diffs.

Important symbols/configuration: it scans `test/data/*/events/*/*/format`, indexes by event name, and lets the user compare two device snapshots. Risks/study notes: this is developer tooling, not production code; it depends on directory listing HTML formats from Python’s `http.server`, so parsing is heuristic and brittle.
