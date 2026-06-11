# Research: sources/pkg-config/parse.c

Source group: `group-007630-6c62d17a2ba3`
Grouped report: `Docs/researches/groups/group-007630-6c62d17a2ba3_research.md`

## `sources/pkg-config/parse.c`
- Purpose: parser for `.pc` package files and dependency/version expressions.
- Important symbols: globals `parse_strict`, `define_prefix`, `prefix_variable`, and on Windows `msvc_syntax`; line reader `read_one_line()` handles comments, escaped `#`, and line continuations; variable expansion via `trim_and_sub()`; dependency tokenizer/parser `split_module_list()` and `parse_module_list()`; field parsers for `Requires`, `Libs`, `Cflags`, `Conflicts`, `URL`; top-level `parse_package_file()` and `parse_package_variable()`.
- Dependencies: GLib string/list/hash/shell helpers, `pkg.h`, libc I/O/ctype; uses `verbose_error()` and `package_get_var()` from the pkg layer.
- Integration role: converts raw `.pc` text into populated `Package` objects, normalizing flags into typed `Flag` nodes and dependency requirements into `RequiredVersion` lists.
- Risks/study notes: parser is intentionally strict and exits on many malformed inputs when `parse_strict` is true; variable substitution is recursive only through repeated lookups, not through a graph pass; `define_prefix` rewrites `prefix`-relative variables based on `pcfiledir`, which is convenient but materially changes parsed metadata.
