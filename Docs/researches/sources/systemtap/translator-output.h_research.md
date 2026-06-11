# Research: sources/systemtap/translator-output.h

Source group: `group-007672-eb10d83da4ac`
Grouped report: `Docs/researches/groups/group-007672-eb10d83da4ac_research.md`

## `sources/systemtap/translator-output.h`
Purpose: declares the translator output helper used for structured source emission with indentation and optional separate header output.

Important symbols/configuration:
- Private state: `buf` for manual stream buffering, `o2` for optional owned file stream, `o` as the active output stream reference, and `tablevel` for indentation depth.
- Public metadata: `filename`, `trailer_p` (“linked before or after main generated source file”), and `hdr` for an associated common-header output context.
- `assert_0_indent()` intentionally does not assert zero indentation; comment explains pass-3 exceptions can bypass cleanup, and malformed generated C is acceptable because an earlier error should stop later compilation.
- `tellp()`/`seekp()` expose stream positioning, so callers may patch generated output in place.

Dependencies:
- Standard C++ I/O headers plus `cassert`.
- No project-specific types beyond integration via callers.

Integration role:
- Serves as the common emission surface used by translation backends instead of writing directly to streams/files.
- Stream-position APIs indicate some generators may reserve and later rewrite regions, which matters for binary/tooling-relevant output layout.

Risks:
- Raw-pointer ownership (`buf`, `o2`, `hdr`) makes lifetime discipline important.
- `seekp()` on arbitrary streams can fail silently depending on stream type/state.
- The relaxed `assert_0_indent()` policy favors error tolerance over invariant enforcement, which can hide formatting bugs until generated code compilation.

Study notes:
- Compare this header with codegen call sites to see whether `hdr` is always used as a sidecar header or sometimes omitted.
- The comment about pass-3 exceptions is a useful clue about translator phase structure and error recovery expectations.
