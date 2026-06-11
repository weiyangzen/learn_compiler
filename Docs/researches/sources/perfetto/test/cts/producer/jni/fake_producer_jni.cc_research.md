# Research: sources/perfetto/test/cts/producer/jni/fake_producer_jni.cc

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/producer/jni/fake_producer_jni.cc`
Purpose: JNI bridge that instantiates `FakeProducer` instances inside app/activity/service processes. Important symbols: global mutex and task-runner pointers, `ListenAndRespond`, and six JNI entry points for setup/quit across activity/service/isolated service. Dependencies: `MaybeLockFreeTaskRunner`, `FakeProducer`, producer socket discovery. Integration role: gives Java app components a native Perfetto producer loop without duplicating logic per process type. Risks/study notes: lifetime is coordinated through raw pointers guarded by a mutex; lock handoff via posted task is subtle but prevents duplicate producer creation.
