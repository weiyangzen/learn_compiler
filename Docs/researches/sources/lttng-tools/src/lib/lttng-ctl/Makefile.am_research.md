# Research: sources/lttng-tools/src/lib/lttng-ctl/Makefile.am

Source group: `group-007338-5d612378cd2a`
Grouped report: `Docs/researches/groups/group-007338-5d612378cd2a_research.md`

## `sources/lttng-tools/src/lib/lttng-ctl/Makefile.am`
- Purpose: Automake recipe for building and installing `liblttng-ctl`.
- Important symbols/configuration: `liblttng_ctl_la_SOURCES` enumerates translation units; `liblttng_ctl_la_LDFLAGS` exports symbols via `liblttng-ctl.sym` and enforces linker version script `liblttng-ctl.map`; `liblttng_ctl_la_LIBADD` links against `libsessiond-comm.la` and `libcommon-lgpl.la`; installs `lttng-ctl.pc`.
- Dependencies: project-wide `aminclude_static.am`, local symbol/version-script files, and common/sessiond communication libraries.
- Integration role: defines the public control library build, packaging, and symbol-visibility policy.
- Risks: symbol export control is split between `.sym` and `.map`, so drift between source and export lists can break ABI promises; `LT_NO_UNDEFINED` means missing symbols fail the link.
- Study notes: the `EXTRA_DIST` ABI reference artifacts indicate ABI tracking is part of the library maintenance process.
