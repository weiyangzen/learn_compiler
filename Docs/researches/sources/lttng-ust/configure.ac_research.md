# Research: sources/lttng-ust/configure.ac

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-ust/configure.ac`
Purpose: main Autoconf script for configuring `lttng-ust`. It defines project/library versions, probes compilers and language features, sets warning/optimization flags, checks headers/libraries/tools, configures optional features (NUMA, Java/JNI agents, Python agent, man pages, SystemTap), and emits a large set of `Makefile`s and generated headers.

Important configuration: version macros (`ust_version_*`, `ust_lib_version_*`, `ust_ctl_lib_version_*`), `AM_CFLAGS`/`AM_CXXFLAGS`/`AM_CPPFLAGS`, required dependencies (`liburcu >= 0.15`, pthreads, libdl), and feature conditionals such as `ENABLE_PYTHON_AGENT`, `ENABLE_NUMA`, `HAVE_CXX`. Integration role: this is the build/ABI control center for the native project; it governs generated config headers, SONAMEs, optional subsystems, and installation/report output.

Risks/study notes: feature availability depends heavily on host headers/tools and cross-compilation context; several paths hard-fail on missing prerequisites. The script also mixes modern checks with historical compatibility logic (Autoconf version branches, Python 3.12 setuptools handling), so changes here can have wide platform impact.
