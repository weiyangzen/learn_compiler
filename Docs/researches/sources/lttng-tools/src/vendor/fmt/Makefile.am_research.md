# Research: sources/lttng-tools/src/vendor/fmt/Makefile.am

Source group: `group-007340-0deaf8b79f1f`
Grouped report: `Docs/researches/groups/group-007340-0deaf8b79f1f_research.md`

## `sources/lttng-tools/src/vendor/fmt/Makefile.am`
Purpose: Automake fragment defining how the vendored `fmt` library is built within `lttng-tools`.

Important symbols/configuration:
- `noinst_LTLIBRARIES = libfmt.la`: build a libtool library for internal use, not installation.
- `libfmt_la_SOURCES` lists header-heavy source set plus compiled translation units `format.cc` and `os.cc`.
- `libfmt_la_CXXFLAGS = $(AM_CXXFLAGS)` inherits project-wide C++ flags.
- `EXTRA_DIST = fmt.cc` distributes an extra file not listed in the library sources.

Dependencies:
- Automake/libtool build system.
- The vendored `fmt` source files listed here.

Integration role:
- Encapsulates `fmt` as an internal vendored dependency rather than a system-installed library.
- Source list shows this vendoring includes both header-only-facing APIs and compiled implementation units.

Risks:
- `fmt.cc` appears in `EXTRA_DIST` but not `libfmt_la_SOURCES`; that suggests packaging compatibility or legacy source layout that can confuse maintainers if they expect it to be compiled.
- ABI and warning behavior depend entirely on project-level `AM_CXXFLAGS`; this file does not pin feature macros locally.

Study notes:
- This file is the build-system anchor for the rest of the visible `fmt` headers.
- `noinst_` indicates consumers are internal to the repository build, reducing external ABI obligations.
