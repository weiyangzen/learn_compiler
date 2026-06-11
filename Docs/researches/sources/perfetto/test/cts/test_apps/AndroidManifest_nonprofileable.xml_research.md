# Research: sources/perfetto/test/cts/test_apps/AndroidManifest_nonprofileable.xml

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/test_apps/AndroidManifest_nonprofileable.xml`
Purpose: manifest for an app that explicitly disables shell profileability. Important config: `<profileable android:shell="true" android:enabled="false"/>`, activity aliases, exported `FileContentProvider`. Dependencies: shared activity/provider implementations. Integration role: negative-permission target for heapprofd/traced_perf CTS tests. Study note: behavior differences on user vs non-user builds are asserted by tests.
