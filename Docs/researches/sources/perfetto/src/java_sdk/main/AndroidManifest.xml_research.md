# Research: sources/perfetto/src/java_sdk/main/AndroidManifest.xml

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/java_sdk/main/AndroidManifest.xml`
Purpose: manifest for the sample Android app packaging the Java SDK demo. It declares the app package and launcher activity.

Important configuration: package `com.google.perfetto.sdk`, `minSdkVersion="31"`, `MainActivity` exported with `MAIN`/`LAUNCHER` intent filter. Integration role: runnable sample app target referenced by instrumentation tests. Risk/study note: exported activity is intentional for launcher visibility.
