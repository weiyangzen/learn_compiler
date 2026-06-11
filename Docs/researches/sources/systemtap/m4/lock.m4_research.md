# Research: sources/systemtap/m4/lock.m4

Source group: `group-007652-c9a9df3b0975`
Grouped report: `Docs/researches/groups/group-007652-c9a9df3b0975_research.md`

## `sources/systemtap/m4/lock.m4`
Purpose: `gl_LOCK` detects pthread read-write locks and recursive mutex support, then exposes lock prerequisites. Important symbols: `HAVE_PTHREAD_RWLOCK`, `HAVE_PTHREAD_MUTEX_RECURSIVE`, `gl_PREREQ_LOCK`. Dependencies: `gl_THREADLIB`, `<pthread.h>`, compile tests with platform exclusions. Integration role: enables bundled intl locking implementation when threaded builds are chosen. Risks/study notes: several explicit platform blacklists show prior false positives; this is capability detection, not a full stress test.
