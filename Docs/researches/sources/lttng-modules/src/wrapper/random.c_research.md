# Research: sources/lttng-modules/src/wrapper/random.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/wrapper/random.c`
Wrapper to read the kernel boot ID from procfs.

Important symbols:
`wrapper_get_bootid()` opens `/proc/sys/kernel/random/boot_id`, reads `BOOT_ID_LEN - 1` bytes with `lttng_kernel_read()`, NUL-terminates, and returns 0 on success.
When `CONFIG_SYSCTL` is absent, it returns `-ENOSYS`.

Dependencies and integration:
Uses kernel file APIs and current task file context for `filp_close()`. Likely supports trace clock UUID or metadata features elsewhere.

Risks/study notes:
Assumes exact boot ID length; any unexpected procfs content length returns `-EINVAL`.
