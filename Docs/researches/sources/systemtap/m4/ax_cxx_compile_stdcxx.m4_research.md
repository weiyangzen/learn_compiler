# Research: sources/systemtap/m4/ax_cxx_compile_stdcxx.m4

Source group: `group-007652-c9a9df3b0975`
Grouped report: `Docs/researches/groups/group-007652-c9a9df3b0975_research.md`

## `sources/systemtap/m4/ax_cxx_compile_stdcxx.m4`
Purpose: autoconf-archive macro `AX_CXX_COMPILE_STDCXX` probes baseline C++11/C++14 support and appends the first working `-std=` switch to `CXX`. Important symbols: `HAVE_CXX11`/`HAVE_CXX14`, `ax_cv_cxx_compile_cxx$1*` cache vars, `_AX_CXX_COMPILE_STDCXX_testbody_*` feature test programs. Dependencies: Autoconf/M4 primitives plus C++ compiler behavior. Integration role: gates whether `main.cxx` and the translator build can rely on modern C++ syntax. Risks/study notes: C++17 is explicitly rejected here; probe success depends on compile-only feature coverage, not full library/runtime conformance.
