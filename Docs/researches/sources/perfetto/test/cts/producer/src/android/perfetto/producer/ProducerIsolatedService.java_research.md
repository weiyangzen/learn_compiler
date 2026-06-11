# Research: sources/perfetto/test/cts/producer/src/android/perfetto/producer/ProducerIsolatedService.java

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/producer/src/android/perfetto/producer/ProducerIsolatedService.java`
Purpose: isolated-process producer host. Important logic: loads JNI library in `onCreate`, spawns a thread to `setupProducer`, returns `START_STICKY`, and quits native runner on destroy. Dependencies: JNI bridge and isolated-process manifest declaration. Integration role: exercises producer behavior from a sandboxed isolated process. Risk/study note: no foreground mode, matching Android isolated-service constraints.
