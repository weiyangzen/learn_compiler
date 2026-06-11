# Research: sources/perfetto/src/java_sdk/test/java/com/google/perfetto/sdk/test/SimpleInstrumentationTest.java

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/java_sdk/test/java/com/google/perfetto/sdk/test/SimpleInstrumentationTest.java`
Purpose: device/instrumentation smoke test for the Java SDK sample. It verifies both tracing output creation and the `@CriticalNative` arithmetic call.

Important symbols: `testDoRunPerfettoMain`, `InstrumentationRegistry.getInstrumentation().getTargetContext()`, assertions on return code/file existence/file length, and `PerfettoExampleWrapper.incrementIntCritical(10) == 11`. Dependencies: AndroidX test runner/platform, JUnit, `PerfettoExampleWrapper`. Integration role: confirms Java/JNI/native library packaging actually works on-device. Risks/study notes: there is an unused static import `assertNotNull`; test only checks non-empty trace, not its semantic contents.
