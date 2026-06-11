# Research: sources/perfetto/test/cts/producer/src/android/perfetto/producer/ProducerService.java

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/producer/src/android/perfetto/producer/ProducerService.java`
Purpose: foreground-service producer host. Important logic: creates a notification and calls `startForeground`, loads JNI, starts producer thread, returns `START_STICKY`, and quits on destroy. Dependencies: notification channel created by `ProducerActivity`, JNI bridge, app resources (`R.mipmap.ic_launcher`). Integration role: tests producer registration from a long-lived foreground service process. Risk/study note: assumes the channel `"service"` already exists when service starts.
