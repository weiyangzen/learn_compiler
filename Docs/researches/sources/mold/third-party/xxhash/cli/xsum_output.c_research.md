# Research: sources/mold/third-party/xxhash/cli/xsum_output.c

Source group: `group-007423-1e7f1ffed35a`
Grouped report: `Docs/researches/groups/group-007423-1e7f1ffed35a_research.md`

## `sources/mold/third-party/xxhash/cli/xsum_output.c`
- Purpose: small logging/output wrapper layer around `XSUM_vfprintf`.
- Important symbols/config: global `XSUM_logLevel = 2`; functions `XSUM_log`, `XSUM_output`, `XSUM_logVerbose`.
- Dependencies/integration: depends on `xsum_os_specific.h` for UTF-8-capable `XSUM_vfprintf`. This centralizes stderr/stdout writes so Windows console handling stays consistent.
- Risks: global log level is process-wide mutable state.
- Study notes: all higher-level CLI messaging should flow through here to preserve encoding behavior.
