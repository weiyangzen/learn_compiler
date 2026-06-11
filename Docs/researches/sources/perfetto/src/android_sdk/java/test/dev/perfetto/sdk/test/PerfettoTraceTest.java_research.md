# Research: sources/perfetto/src/android_sdk/java/test/dev/perfetto/sdk/test/PerfettoTraceTest.java

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/java/test/dev/perfetto/sdk/test/PerfettoTraceTest.java`
Comprehensive instrumentation/host test suite covering category registration, debug annotations, flows, named/counter tracks, proto encoding, string interning, trigger activation, and GC-driven native cleanup. It builds trace configs via generated proto classes, emits events, parses returned trace bytes, and asserts on decoded `TracePacket` contents plus native allocation stats. Integration role: executable spec for Java/JNI/native SDK behavior. Risks/study notes: tests rely heavily on interned data layout and host stubs, and `testFreeNativeMemoryWhenJavaObjectGCed` is intentionally GC-sensitive.
