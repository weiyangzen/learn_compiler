# Research: sources/perfetto/test/cts/test_apps/AndroidManifest_profileable.xml

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/test_apps/AndroidManifest_profileable.xml`
Purpose: manifest for a shell-profileable test app. Important config: `<profileable android:shell="true"/>`, activity aliases including Java OOM activity, exported `FileContentProvider`. Dependencies: shared app classes. Integration role: positive-permission target distinct from fully debuggable apps. Risk/study note: this is the middle ground used to validate profileability without full debuggability.
