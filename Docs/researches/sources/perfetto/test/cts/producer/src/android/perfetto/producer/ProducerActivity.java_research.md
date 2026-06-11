# Research: sources/perfetto/test/cts/producer/src/android/perfetto/producer/ProducerActivity.java

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/producer/src/android/perfetto/producer/ProducerActivity.java`
Purpose: launcher activity that starts producer services and a producer in the activity process. Important logic: creates notification channels, starts foreground/non-foreground services, loads `perfettocts_jni`, and spawns a thread to call `setupProducer`; `onDestroy` calls `quitTaskRunner`. Dependencies: JNI methods and the two service classes. Integration role: bootstraps all producer process variants for CTS coverage. Risk/study note: repeated resumes could request service starts again, though native side guards duplicate producers.
