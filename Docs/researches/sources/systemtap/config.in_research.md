# Research: sources/systemtap/config.in

Source group: `group-007646-ae73802c43ed`
Grouped report: `Docs/researches/groups/group-007646-ae73802c43ed_research.md`

## `sources/systemtap/config.in`
- Purpose: Autoconf-generated template for the project configuration header; it enumerates compile-time feature macros, platform knobs, and package metadata placeholders.
- Important symbols/configuration:
  - Feature toggles relevant to this subset include `HAVE_NSS`, `HAVE_AVAHI`, `HAVE_OPENSSL`, `HAVE_LANGUAGE_SERVER_SUPPORT`, `HAVE_DYNINST`, `HAVE_LIBDEBUGINFOD`, `HAVE_MONITOR_LIBS`, `ENABLE_PROLOGUES`, `ENABLE_SDT_PROBES`, `NEED_BASE_CLIENT_CODE`.
  - Package/version metadata placeholders: `PACKAGE*`, `VERSION`, `STAP_PREFIX`, `STAP_EXTRA_VERSION`.
  - Platform-compatibility macros control large-file/time behavior and expose GNU/POSIX/vendor extensions.
- Dependencies/integration:
  - `config.h` generated from this template gates large portions of the codebase at compile time; in this work item it directly controls whether the NSS backend and optional Avahi bits exist.
  - Build system must substitute these `#undef` markers with `#define` values based on configure-time probes.
- Risks:
  - Research on any file guarded by feature macros must distinguish compiled versus dead code paths for a given build.
  - Misdetected configure probes can change security- and transport-relevant behavior substantially, especially around NSS/OpenSSL/server-client support.
- Study notes:
  - Treat this as build-time capability inventory, not runtime logic.
  - For subset-A work, `HAVE_NSS` and `HAVE_AVAHI` are the key switches tying the command-line/server code to actual compiled functionality.
