# Research: sources/perfetto/src/trace_redaction/frame_cookie.h

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/frame_cookie.h`
- Purpose: plain data carrier for frame-cookie attribution.
- Important symbols: `struct FrameCookie { ts, pid, cookie; }`.
- Dependencies: only fixed-width integer types.
- Integration role: shared record format between cookie collection, reduction, and filtering stages.
- Risks/study notes: no namespace is declared in this file, so the struct lives in the global namespace despite surrounding subsystem code using `perfetto::trace_redaction`.
