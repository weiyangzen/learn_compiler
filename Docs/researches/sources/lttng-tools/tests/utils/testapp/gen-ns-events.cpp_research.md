# Research: sources/lttng-tools/tests/utils/testapp/gen-ns-events.cpp

Source group: `group-007349-ef62b5e3d1f4`
Grouped report: `Docs/researches/groups/group-007349-ef62b5e3d1f4_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ns-events.cpp`
Purpose: namespace-related test helper that unshares a requested namespace and coordinates pre/post-unshare synchronization.

Important symbols/configuration: popt options `--ns`, `--before`, `--after`, `--signal`, `--debug`; compatibility `CLONE_NEW*` defines for older libc headers; `get_ns_inum()` reads namespace inode numbers from `/proc/thread-self/ns/...` or `/proc/self/task/...`; `unshare_and_emit_events()` performs the actual `unshare()` and sync-file protocol.

Dependencies/integration: depends on `signal-helper.hpp`, `utils.h`, `popt`, Linux namespace APIs, and internal `lttng_gettid()`.

Risks: despite the name, it does not itself emit tracepoints in the visible code; its role is to change namespace state so traced syscalls/UST activity elsewhere can observe it. The fallback `snprintf` path building `"/proc/self/task/%d/%s/net"` looks suspicious and may be malformed for non-net namespaces.

Study notes: tests invoking `user` namespace are expected to fail for multithreaded UST cases, and the file documents that explicitly.
