# Research: sources/systemtap/stap-profile-annotate.in

Source group: `group-007661-99c1a5e87bd4`
Grouped report: `Docs/researches/groups/group-007661-99c1a5e87bd4_research.md`

## `sources/systemtap/stap-profile-annotate.in`
- Purpose: Python 3 profiling helper that runs an embedded SystemTap script, collects per-buildid/user-address hit counts, resolves them through debuginfod and `eu-addr2line`, and emits annotated source files or stdout.
- Important symbols: embedded `stap_script` aggregates hits by `umodbuildid(uaddr())` and `umodaddr(uaddr())`; `BuildIDProfile` stores address counts and maps them to source lines; `SourceLineProfile.report()` renders hit counts with optional context windows into `profile-<buildid>/...`; CLI supports `-x/-c`, `-d`, `-e`, `-T`, `-w`, `-p`, `-s`, `-v`.
- Dependencies/config: requires `DEBUGINFOD_URLS`, `debuginfod-find`, `eu-addr2line`, a functioning `stap` binary (`@prefix@/bin/stap` by default), and filesystem write access for temp/profile output.
- Integration role: post-processing/reporting tool layered on top of SystemTap profiling probes for source-level hotspot annotation.
- Risks/study notes: a few likely bugs are visible in exception messages (`self.bid`/`DB_URL` typos instead of `self.buildid`/`DB_URLS`); uses `/tmp/<buildid>addrs.txt` predictable filenames rather than secure temp paths for addr lists; path sanitization tries to block `..` escape but is ad hoc; broad exception swallowing can hide failed external-tool resolution.
