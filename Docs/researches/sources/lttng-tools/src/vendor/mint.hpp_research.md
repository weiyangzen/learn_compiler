# Research: sources/lttng-tools/src/vendor/mint.hpp

Source group: `group-007343-8ece0a7fd478`
Grouped report: `Docs/researches/groups/group-007343-8ece0a7fd478_research.md`

## `sources/lttng-tools/src/vendor/mint.hpp`
- Purpose: header-only parser that converts lightweight inline markup like `[!r]...[/]` into ANSI SGR terminal escape sequences, or strips tags when emission is disabled.
- Important symbols/config: `mint::internal::Parser` does all parsing with a fixed `Stack` of 5 frames, `StackFrame` stores inherited style flags/colors, `hasTerminalSupport()` caches TTY/`TERM` checks via `std::call_once`, and public API is `mint()`, `escape()`, `escapeAnsi()`, plus `enum class When`.
- Dependencies/integration/risk: Linux-/POSIX-oriented via `isatty`, `fstat`, `STDOUT_FILENO`, `sys/stat.h`, `unistd.h`; integration role is presentation-only string post-processing. Main risks are shallow maximum nesting, strict parser errors on malformed tags/escapes, and simplistic ANSI stripping that removes any `ESC[`...`m` sequence without deeper validation.
