# Research: sources/mold/src/signal-win32.cc

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/src/signal-win32.cc`
Windows equivalent of crash cleanup/reporting. `cleanup` unlinks the temp file, `errno_string` formats `GetLastError`, and a vectored exception handler detects `EXCEPTION_IN_PAGE_ERROR` against the mapped output buffer or stack overflow, prints a short diagnostic, and exits. It integrates with Windows mmap-like paging behavior; main risk is broad process termination with minimal recovery/context and reliance on global output buffer bounds.
