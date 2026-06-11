# Research: sources/systemtap/testsuite/systemtap.syscall/ptrace.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/ptrace.c`
Purpose: comprehensive `ptrace` decoder stress test spanning generic, modern, and arch-specific requests plus many header-compatibility workarounds. Important symbols include the `PT_*` to `PTRACE_*` alias fixes, s390 conflict workaround for `PTRACE_GETREGS`, large `regbuf`, `iov`, and optional `ptrace_area`/`ptrace_peeksiginfo_args`.  
Dependencies/integration: child calls `PTRACE_TRACEME`, parent waits, continues child, then intentionally issues mostly failing requests against the unreaped dead child to observe argument formatting instead of semantics. Risks/study notes: this file is heavily ABI-sensitive, contains multiple architecture/header hacks, and is valuable for understanding how SystemTap maps enum-like request numbers to symbolic names.
