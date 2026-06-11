# Research: sources/mold/third-party/tbb/src/tbb/rml_thread_monitor.h

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/rml_thread_monitor.h`
- Purpose: platform-abstracted monitor for blocking/waking a single waiter plus portable thread creation/join/detach helpers for RML internals.
- Important symbols/config: `thread_monitor` wraps `binary_semaphore` and `my_notified` to prevent double notification; `launch/join/detach_thread` are specialized for WinAPI or POSIX; `AVOID_64K_ALIASING` mitigates Windows stack aliasing.
- Dependencies/integration/risk: depends on OS threading APIs, `semaphore.h`, `itt_notify.h`, and `handle_perror`. Integration role is low-level worker-thread lifecycle management. Risks: `wait()` assumes at most one waiter; POSIX thread launch retries `EAGAIN` but otherwise throws via `handle_perror`; on Windows there are special processor-group and Windows Store paths.
