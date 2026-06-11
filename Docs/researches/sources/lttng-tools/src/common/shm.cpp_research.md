# Research: sources/lttng-tools/src/common/shm.cpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/shm.cpp`
Implements shared-memory helpers for UST/sessiond coordination. `shm_ust_get_mmap()` opens or creates a wait shm/file, truncates it to one page, mmaps it shared, and returns the mapping; `shm_create_anonymous()` creates a temporary POSIX shm object and immediately unlinks it.
Important internal logic is in `get_wait_shm()`, which works around `fs.protected_regular` by retrying without `O_CREAT` on `EACCES`, sets ownership/permissions differently for global vs user sessiond, and logs aggressively on failure.
Integration role is startup/registration synchronization between sessiond and applications. Risks: races around `shm_open`/`ftruncate`, Linux/systemd-specific filesystem behavior called out in comments, and permission/ownership mistakes would break tracing globally.
