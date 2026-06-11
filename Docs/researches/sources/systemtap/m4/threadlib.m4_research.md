# Research: sources/systemtap/m4/threadlib.m4

Source group: `group-007652-c9a9df3b0975`
Grouped report: `Docs/researches/groups/group-007652-c9a9df3b0975_research.md`

## `sources/systemtap/m4/threadlib.m4`
Purpose: full thread-library selection logic for POSIX, Solaris threads, GNU Pth, or Windows; also manages weak-symbol use and required CPPFLAGS. Important symbols: `gl_THREADLIB_EARLY`, `gl_THREADLIB`, `LIBTHREAD`, `LTLIBTHREAD`, `LIBMULTITHREAD`, `USE_POSIX_THREADS`, `USE_SOLARIS_THREADS`, `USE_PTH_THREADS`, `USE_WINDOWS_THREADS`, `PTHREAD_IN_USE_DETECTION_HARD`. Dependencies: host OS heuristics, pthread headers/libs, `AC_LIB_LINKFLAGS([pth])`, weak-symbol tests. Integration role: shared threading portability layer feeding `lock.m4` and bundled intl. Risks/study notes: extremely branchy and historically tuned; incorrect weak-symbol or flag selection can cause silent runtime thread misdetection.
