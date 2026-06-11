# Research: sources/perfetto/src/profiling/memory/client_api_factory_android.cc

Source group: `group-007489-8d9b0324b524`
Grouped report: `Docs/researches/groups/group-007489-8d9b0324b524_research.md`

## `sources/perfetto/src/profiling/memory/client_api_factory_android.cc`
- Purpose: Android factory implementation that connects the client API to the central heapprofd daemon socket.
- Important symbols/config: `ConstructClient` calls `Client::ConnectToHeapprofd(kHeapprofdSocketFile)` then `CreateAndHandshake`; `StartHeapprofdIfStatic` is a no-op here.
- Dependencies: Android build flag enforcement, `UnixSocketRaw`, `Client`, `kHeapprofdSocketFile` from wire protocol/internal config.
- Integration role: this is the normal production path for Android central-daemon profiling.
- Risks: any failure to connect or handshake just returns `nullptr`, causing API init to fail quietly at higher layers except for logging.
- Study notes: compile-time `#error` ensures this file is not used off Android.
