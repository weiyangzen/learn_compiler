# Research: sources/lttng-tools/src/vendor/fmt/fmt.cc

Source group: `group-007341-adc297fb395e`
Grouped report: `Docs/researches/groups/group-007341-adc297fb395e_research.md`

## `sources/lttng-tools/src/vendor/fmt/fmt.cc`
Purpose: C++20 module interface unit for `{fmt}`. It packages the vendored library as `export module fmt;` and pulls the normal headers and implementation sources into module form.

Important symbols/configuration:
Uses a global module fragment to include system headers before `export module fmt;`.
Defines `FMT_EXPORT`, `FMT_BEGIN_EXPORT`, and `FMT_END_EXPORT` for module export semantics.
`FMT_ATTACH_TO_GLOBAL_MODULE` allows declarations to be detached from the named module for mixed import/include builds with traditional symbol mangling.
`FMT_OS` defaults to `1` and gates inclusion of `fmt/os.h` plus `os.cc`.
After exporting headers, it includes `format.cc` and optionally `os.cc`; on non-GCC it uses `module :private;`.

Dependencies:
Directly aggregates the entire vendored public surface: `args.h`, `chrono.h`, `color.h`, `compile.h`, `format.h`, `os.h`, `ostream.h`, `printf.h`, `ranges.h`, `std.h`, `xchar.h`.
Heavy standard library dependency set is visible, with platform-specific branches for Windows, Apple/FreeBSD, POSIX I/O, and optional `import std`.

Integration role:
This file is the module-packaging entrypoint. It turns a header/implementation library into an importable module while still supporting legacy linkage modes via `FMT_ATTACH_TO_GLOBAL_MODULE`.

Risks:
Build behavior depends heavily on compiler/module support and macros like `FMT_IMPORT_STD`, `FMT_ATTACH_TO_GLOBAL_MODULE`, and `FMT_OS`.
Including implementation `.cc` files from inside the module means ODR/build-system assumptions differ from traditional separately compiled translation units.
Platform header branching is broad; portability issues here will surface at build-system and ABI boundaries, not at the formatting API layer.

Study notes:
Read this as packaging glue, not algorithmic code.
The interesting design choice is dual-mode support: named module export plus optional traditional-library semantics in the same source.
