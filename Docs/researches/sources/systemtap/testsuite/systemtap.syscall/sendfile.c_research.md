# Research: sources/systemtap/testsuite/systemtap.syscall/sendfile.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/sendfile.c`
Purpose: covers `sendfile`/`sendfile64` with a small file-to-file transfer plus invalid fd, invalid offset pointer, and huge count cases. Important symbols are `off_t offset`, fixed `buff[22]`, and comments about older kernels requiring socket output.  
Dependencies/integration: creates source and destination files and cleans them up. Risks/study notes: success vs `EINVAL` for file output is kernel-version dependent, so the test mostly locks down argument rendering.
