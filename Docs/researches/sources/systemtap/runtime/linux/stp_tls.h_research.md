# Research: sources/systemtap/runtime/linux/stp_tls.h

Source group: `group-007657-7e512726aee1`
Grouped report: `Docs/researches/groups/group-007657-7e512726aee1_research.md`

## `sources/systemtap/runtime/linux/stp_tls.h`
- Declares minimal TLS layout types needed to inspect glibc-style thread-local storage on Linux: `struct tcbhead`, `struct dtv_pointer`, and `union dtv`.
- Purpose is ABI description, not active logic: the thread pointer points to `tcbhead`, whose `dtv` references TLS blocks for the executable and DSOs.
- Integration role: supports runtime code that decodes user TLS layout directly.
- Risks/study notes: this is architecture/libc-layout sensitive. Comments explicitly cite redacted glibc headers, so correctness depends on matching the expected userspace ABI.
