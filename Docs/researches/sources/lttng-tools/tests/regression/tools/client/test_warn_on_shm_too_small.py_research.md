# Research: sources/lttng-tools/tests/regression/tools/client/test_warn_on_shm_too_small.py

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/client/test_warn_on_shm_too_small.py`
- Purpose: regression test for CLI warning emission when a session’s shared-memory mount is smaller than the estimated buffer requirement.
- Key flow: `test_shm_warning()` mounts a temporary `tmpfs` at 64 MiB, derives `subbuf_size` from `target_usage_mib / ncpus / nchannels / 2`, creates sessions/channels through `lttngtest.LTTngClient`, starts tracing with `_run_cmd("start ...")`, and checks whether `"Warning"` appears on stderr.
- Dependencies: root privileges, `mount`/`umount`, Python `os.cpu_count()`, and `lttngtest.lttngctl` enums for buffer allocation/sharing policy.
- Integration role: exercises the client-side sizing heuristic against combinations of snapshot mode, channel count, and `PerCPU` vs `PerChannel` allocation.
- Risks: typo `tag.diagnostic(subbuf_size)` would raise if a computed sub-buffer size is not a power of two; `subbuf_size` is formatted as `"{}M"` although computation starts from MiB arithmetic and may become large after `PerChannel` adjustment; direct use of private `_run_cmd()` ties the test to harness internals.
- Study note: the `tests` matrix encodes the expected threshold behavior; that matrix is the real spec here.
