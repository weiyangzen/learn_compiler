# Research: sources/systemtap/runtime/linux/probe_lock.h

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/probe_lock.h`
Purpose: defines multi-lock acquisition/release helpers for probe-side locking with timeout/skip behavior. Key symbols/deps: `struct stp_probe_lock`, `stp_lock_probe()`, `stp_unlock_probe()`, optional timing counters, `MAXTRYLOCK`, `TRYLOCKDELAY`, and `skipped_count()`. Integration/risk/study: protects generated probe critical sections while avoiding indefinite spinning; on contention exhaustion it increments skip counters and unwinds already acquired locks.
