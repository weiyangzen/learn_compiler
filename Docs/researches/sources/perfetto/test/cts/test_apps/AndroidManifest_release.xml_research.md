# Research: sources/perfetto/test/cts/test_apps/AndroidManifest_release.xml

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/test_apps/AndroidManifest_release.xml`
Purpose: manifest for a normal release-style app with no debug/profileable flags. Important config: activity aliases and exported `FileContentProvider`, but no `debuggable` or `profileable` declarations. Dependencies: shared app classes. Integration role: baseline negative target for permission-sensitive profiling tests. Study note: CTS expects reduced or empty data on user builds for this package.
