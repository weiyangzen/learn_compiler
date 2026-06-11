# Research: sources/mold/third-party/zstd/lib/common/debug.h

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/lib/common/debug.h`
- Purpose/role: internal debug/assert/tracing control header. It defines `DEBUG_STATIC_ASSERT`, the `DEBUGLEVEL` model, optional dependency injection via `zstd_deps.h`, and runtime trace macros `RAWLOG` / `DEBUGLOG`.
- Risks/study notes: runtime tracing exists only for `DEBUGLEVEL >= 2`, and `g_debuglevel` is process-global and not thread-safe. Many internal error macros depend on `RAWLOG`, so this header quietly affects observability across the library.
