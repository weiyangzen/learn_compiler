# Research: sources/lttng-tools/src/vendor/msgpack/Makefile.am

Source group: `group-007343-8ece0a7fd478`
Grouped report: `Docs/researches/groups/group-007343-8ece0a7fd478_research.md`

## `sources/lttng-tools/src/vendor/msgpack/Makefile.am`
- Purpose: Automake manifest for building the vendored MessagePack C subset as private libtool archive `libmsgpack.la`.
- Important symbols/config: `AM_CPPFLAGS = -I$(top_srcdir)/src` exposes LTTng headers; `AM_CFLAGS += -fvisibility=hidden` reduces exported ELF visibility; `noinst_LTLIBRARIES` keeps the library internal to the build.
- Dependencies/integration/risk: source list defines the exact vendored surface compiled into `lttng-tools`; ABI visibility and inclusion path are controlled here, so changes can affect symbol export and build composition even when code is untouched.
