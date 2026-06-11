# Research: sources/lttng-ust/m4/ax_cxx_compile_stdcxx.m4

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/m4/ax_cxx_compile_stdcxx.m4`
Purpose: detect and enable baseline C++11/14/17/20 support. It tries default mode first, then GNU and strict switches, caches per-switch results, updates `CXX`/`CXXCPP`, defines `HAVE_CXX$VERSION`, and can fail hard if support is mandatory. Dependencies are Autoconf C++ language support and large embedded test bodies covering representative language features. Integration role is build configuration for any C++-using subset; study note: the test source doubles as documentation of the minimum accepted feature set.
