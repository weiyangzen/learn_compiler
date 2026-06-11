# Research: sources/perfetto/src/android_sdk/java/main/dev/perfetto/sdk/PerfettoTrace.java

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/java/main/dev/perfetto/sdk/PerfettoTrace.java`
Primary Java SDK API. It defines event type constants, `Category` native lifecycle/registration wrapper, `Session` start/stop helper, static event factories (`instant`, `begin`, `end`, `counter`), track UUID helpers, trigger activation, and optional debug-mode checks. Integration role: user-facing facade over JNI `sdk_for_jni` tracing primitives. Risks: registration state is partly asynchronous (`sAttemptedSystemRegistration` only records attempt), `Category` mixes `volatile` fields with synchronized methods, and the method name `getAttempedSystemRegistration` contains a typo that becomes API.
