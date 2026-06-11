# Research: sources/sysprof/contrib/elfparser/demangle.cpp

Source group: `group-007631-d4d1a96a12cb`
Grouped report: `Docs/researches/groups/group-007631-d4d1a96a12cb_research.md`

## `sources/sysprof/contrib/elfparser/demangle.cpp`
- Purpose: thin C++ wrapper around `abi::__cxa_demangle()` for C++ symbol names.
- Key symbols/config: `sysprof_cplus_demangle()` returns a newly allocated GLib string or `NULL`; converts the libstdc++/libc++ heap result into `g_strdup()` ownership.
- Dependencies/integration: depends on `<cxxabi.h>`, `free()`, and GLib allocation semantics; used by `elf_demangle()` in `elfparser.c`.
- Risks/study notes: ignores `status`, so all failures collapse to `NULL`; ABI availability is toolchain-dependent, but ownership behavior is clear and safe.
