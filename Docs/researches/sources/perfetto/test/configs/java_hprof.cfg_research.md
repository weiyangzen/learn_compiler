# Research: sources/perfetto/test/configs/java_hprof.cfg

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/configs/java_hprof.cfg`
Purpose: Java heap dump config. Important config: one large ring buffer, datasource `android.java_hprof` targeting `com.google.android.inputmethod.latin`, 60-second duration, `write_into_file: true`. Dependencies: Java hprof producer support in ART/Perfetto integration. Integration role: sample/config fixture for heap graph dumps. Risk/study note: JVM/ART dump stability is environment-sensitive and can be intrusive.
