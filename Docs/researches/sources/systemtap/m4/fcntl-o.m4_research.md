# Research: sources/systemtap/m4/fcntl-o.m4

Source group: `group-007652-c9a9df3b0975`
Grouped report: `Docs/researches/groups/group-007652-c9a9df3b0975_research.md`

## `sources/systemtap/m4/fcntl-o.m4`
Purpose: `gl_FCNTL_O_FLAGS` runtime-tests whether `O_NOATIME` and `O_NOFOLLOW` actually work, not just whether they compile. Important symbols: `HAVE_WORKING_O_NOATIME`, `HAVE_WORKING_O_NOFOLLOW`, cache var `gl_cv_header_working_fcntl_h`. Dependencies: `open`, `symlink`, `stat`, `read`, `sleep`, `fcntl.h`, and runnable test binaries. Integration role: hardens gettext/intl file handling against kernels/libcs that expose unusable flags. Risks/study notes: cross-compiling pessimistically disables both flags; the Windows fallback branch contains a suspicious `# defined sleep(n)` typo in the provided snippet.
