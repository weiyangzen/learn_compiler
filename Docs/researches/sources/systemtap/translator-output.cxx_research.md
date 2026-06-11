# Research: sources/systemtap/translator-output.cxx

Source group: `group-007672-eb10d83da4ac`
Grouped report: `Docs/researches/groups/group-007672-eb10d83da4ac_research.md`

## `sources/systemtap/translator-output.cxx`
Purpose: implements `translator_output`, a small pretty-printing/output context used by the translator when generating source files.

Important symbols/configuration:
- `translator_output(ostream&)` wraps an existing stream without owning it.
- `translator_output(const string&, size_t)` opens an owned `ofstream`, allocates a manual buffer, and applies it via `pubsetbuf`.
- `new_common_header(...)` replaces `hdr` with a new `translator_output`, implying a secondary generated header stream/file such as `stap_common.h`.
- `close()` only closes the owned file stream (`o2`).
- `newline(int indent)` adjusts `tablevel`, emits newline plus two-space indentation per level, and flushes/asserts on underflow.
- `indent(int indent)` changes indentation without emitting a newline.
- `line()` returns the raw stream for direct writes.

Dependencies:
- Implementation depends only on standard library stream/string facilities and its own header.
- Uses `assert`, so indentation underflow is a debug-time contract check.

Integration role:
- This is low-level infrastructure shared by translation code; it standardizes formatting and allows codegen to manage multiple output streams, including a companion header.
- `filename` and `trailer_p` are not used here, but the class layout suggests higher layers use them for link/order management of generated artifacts.

Risks:
- `hdr` is heap-managed and replaced with `delete hdr`, but the destructor does not delete `hdr`; ownership/lifetime likely lives elsewhere or leaks if not handled externally.
- `newline`/`indent` cast negative values through unsigned comparisons; the assert guards misuse, but the logic is subtle and worth checking in callers.
- No open/error-state validation for `ofstream`; failed file creation would propagate as bad stream state rather than explicit error handling.

Study notes:
- Inspect callers for how `hdr`, `trailer_p`, and `close()` are coordinated; this file alone does not establish full ownership semantics.
- The formatting policy is fixed at two spaces per indent level.
