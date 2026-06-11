# Research: sources/perfetto/include/perfetto/ext/base/subprocess.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/subprocess.h`
Purpose: high-level subprocess management for exec/fork-style launching, stdio piping, output capture, waiting, and killing. Important symbols: `Subprocess`, `Args`, `ResourceUsage`, `Start`, `Wait`, `Call`, `Kill`, `KillAndWaitForTermination`, plus platform-specific state in `MovableState`. Dependencies/integration: built atop `Pipe`, `EventFd`, `ScopedPlatformHandle`, and OS process primitives; also supports a test-only post-fork entrypoint. Risks/study: semantics are intentionally strict around zombies, signal handling, FD preservation, and destructive cleanup; the test-only fork callback is especially subtle in multithreaded code.
