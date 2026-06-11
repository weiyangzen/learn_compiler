# Research: sources/mold/third-party/tbb/src/tbb/environment.h

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/environment.h`
- Purpose: tiny helpers for reading boolean and integral environment variables.
- Important symbols: `GetBoolEnvironmentVariable`, `GetIntegralEnvironmentVariable`.
- Behavior: boolean parsing accepts only optional spaces, a single `'1'`, then optional spaces; integral parsing uses `strtol`, rejects negatives, range errors, and trailing non-space text.
- Configuration: Win8 UI builds stub both helpers to `false`/`-1`.
- Integration role: used by initialization and dynamic loading paths for toggles like `TBB_VERSION` and sanitizer-related behavior.
- Risks: no support for common truthy strings (`true`, `yes`); `GetIntegralEnvironmentVariable` uses `long`, so width is platform-dependent.
