# Research: sources/lttng-tools/m4/ax_have_epoll.m4

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/m4/ax_have_epoll.m4`
Purpose: probes Linux `epoll` and `epoll_pwait` availability with both headers and link checks. Symbols/config: `AX_HAVE_EPOLL`, `AX_HAVE_EPOLL_PWAIT`, cached `ax_cv_have_epoll*`. Depends on `<sys/epoll.h>`, optional `<linux/version.h>`, and successful link of syscalls/stubs. Integration role: feature-gates Linux event-loop implementations. Risks/study notes: header-version check can mismatch the running kernel, and glibc stubs mean compile/link checks are only a partial runtime guarantee.
