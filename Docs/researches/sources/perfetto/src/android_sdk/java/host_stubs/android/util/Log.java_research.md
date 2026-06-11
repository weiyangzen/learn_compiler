# Research: sources/perfetto/src/android_sdk/java/host_stubs/android/util/Log.java

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/java/host_stubs/android/util/Log.java`
Host logger shim mapping Android log levels to `System.err`. All methods return `0` and optionally print stack traces. Integration role: make test logging visible under JUnit. Risk: no filtering/tags semantics beyond formatted stderr output.
