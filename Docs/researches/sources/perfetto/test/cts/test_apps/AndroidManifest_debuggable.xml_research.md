# Research: sources/perfetto/test/cts/test_apps/AndroidManifest_debuggable.xml

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/test_apps/AndroidManifest_debuggable.xml`
Purpose: debuggable test app manifest used by profiling CTS cases. Important config: `android:debuggable="true"` and `android:vmSafeMode="true"` to reduce JIT/fork deadlock risk, aliases for several activities under the debuggable package namespace, exported `FileContentProvider`. Dependencies: shared activity/provider classes in the test app source set. Integration role: target app with maximal profiling visibility and controlled ART behavior. Study note: comments explain why disabling JIT matters specifically for Java heap dump reliability.
