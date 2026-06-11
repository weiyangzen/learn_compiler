# Research: sources/lttng-tools/extras/bindings/swig/python/Makefile.am

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/extras/bindings/swig/python/Makefile.am`
Build recipe for the SWIG Python module: generates `lttng.i` from `lttng.i.in`, compiles `lttng_wrap.c`, installs `lttng.py` plus `_lttng.la`, and links against `liblttng-ctl`, `libsessiond-comm`, and `libcommon-gpl`. It also weakens warning policy for generated SWIG code and forces C++ link mode with a fake `dummy.cpp` because the module depends on `libstdc++`. Main risks are generated-code warning churn, dependency on `PYTHON_INCLUDE`, and fragile SWIG/version interactions.
