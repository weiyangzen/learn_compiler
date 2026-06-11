# Research: sources/perfetto/src/trace_processor/perfetto_sql/parser/BUILD.gn

Source group: `group-007522-a7e9975f8977`
Grouped report: `Docs/researches/groups/group-007522-a7e9975f8977_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/parser/BUILD.gn`
- Purpose: GN definitions for parser-related source sets and unit-test targets.
- Important configuration: `intrinsic_macro_expansion` is split out as its own source set; `parser` adds warning suppressions `-Wno-old-style-cast` and `-Wno-switch-enum`; test-only targets `unittests` and `test_utils` package parser tests/helpers.
- Dependencies: parser depends on syntaqlite, SQLite, base, metatrace, sql argument utilities, and intrinsic macro expansion.
- Integration role: separates reusable macro-expansion support from the main parser and exposes unit-test assembly.
- Risks/study notes: warning suppressions indicate deliberate interop with generated/C-style parser APIs.
