# Research: sources/sysprof/contrib/elfparser/rust-demangle.h

Source group: `group-007631-d4d1a96a12cb`
Grouped report: `Docs/researches/groups/group-007631-d4d1a96a12cb_research.md`

## `sources/sysprof/contrib/elfparser/rust-demangle.h`
- Purpose: internal header for Rust demangling entry points.
- Key symbols/config: exports hidden `sysprof_rust_demangle_with_callback()` and `sysprof_rust_demangle()`; defines `RUST_DEMANGLE_FLAG_VERBOSE`.
- Dependencies/integration: GLib visibility macros plus standard `stdbool.h`/`stddef.h`; included by `elfparser.c` and the implementation itself.
- Risks/study notes: internal visibility keeps this out of public ABI, which is appropriate for bundled third-party code.
