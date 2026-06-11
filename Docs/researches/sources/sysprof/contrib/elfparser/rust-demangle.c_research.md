# Research: sources/sysprof/contrib/elfparser/rust-demangle.c

Source group: `group-007631-d4d1a96a12cb`
Grouped report: `Docs/researches/groups/group-007631-d4d1a96a12cb_research.md`

## `sources/sysprof/contrib/elfparser/rust-demangle.c`
- Purpose: bundled Rust symbol demangler implementation supporting legacy and v0 mangling schemes, adapted for Sysprof.
- Key symbols/config: `sysprof_rust_demangle_with_callback()` streams output through a callback; `sysprof_rust_demangle()` builds a heap string; parser/demangler state lives in `struct rust_demangler`; verbose flag is `RUST_DEMANGLE_FLAG_VERBOSE`.
- Dependencies/integration: imported upstream code with Sysprof prefixing and GLib string duplication; `elf_demangle()` prefers this before C++ demangling because some legacy Rust symbols partially demangle as C++.
- Risks/study notes: large hand-written parser with many correctness checks and backreferences, so it is parser-sensitive code worth fuzzing; uses `malloc`/`realloc` internally and only converts to `g_strdup()` at the public string-returning boundary.
