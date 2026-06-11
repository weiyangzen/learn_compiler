# Research: sources/systemtap/testsuite/systemtap.syscall/statfs.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/statfs.c`
Purpose: covers `ustat`, `statfs`, `fstatfs`, and explicit `statfs64`/`fstatfs64` wrappers, including deprecation handling for `ustat`. Important symbols are `__USTAT_NOT_DEPRECATED`, raw wrappers for `__ustat`, `__statfs64`, `__fstatfs64`, and both `statfs` struct variants.  
Dependencies/integration: creates a file, captures `st_dev`, and probes filesystem stat calls against that object. Risks/study notes: very ABI-focused; the wrappers exist specifically to bypass glibc’s transparent large-file redirection.
