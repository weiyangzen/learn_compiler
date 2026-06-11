# Research: sources/lttng-tools/m4/ax_cxx_compile_stdcxx.m4

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/m4/ax_cxx_compile_stdcxx.m4`
Purpose: negotiates C++ standard support and updates `CXX`/`CXXCPP` accordingly. Symbols/config: `AX_CXX_COMPILE_STDCXX`, `HAVE_CXX11/14/17/20/23`, many large embedded test bodies. Depends on C++ compiler behavior across GNU, HP, Cray, and MSVC-style switches. Integration role: foundational toolchain gate for C++ code in this tree. Risks/study notes: compile probes are intentionally broad but still test only baseline language features; changing compiler flags in `CXX` at configure time can affect downstream feature detection order.
