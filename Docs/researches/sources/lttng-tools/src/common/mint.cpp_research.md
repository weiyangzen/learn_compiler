# Research: sources/lttng-tools/src/common/mint.cpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/mint.cpp`
- Purpose: thin runtime wrapper around vendored `mint` markup processing, adding environment-controlled color policy and exception-to-string fallback behavior.
- Important symbols: internal `when()` cache, `lttng::mint()`, `mint_escape()`, and `mint_escape_ansi()`.
- Dependencies: `vendor/mint.hpp`, libc environment access (`getenv`), `std::once_flag`, `std::runtime_error`.
- Integration role: centralizes terminal-color policy for higher-level CLI formatting code instead of exposing vendored API details everywhere.
- Risks/study notes: `when()` is intentionally one-shot cached, so later environment changes are ignored; `NO_COLOR` overrides `LTTNG_TERM_COLOR`; markup parse failures are surfaced as plain text error strings instead of exceptions, so callers must treat output as user-visible text, not as guaranteed formatted content.
