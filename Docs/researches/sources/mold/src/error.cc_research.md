# Research: sources/mold/src/error.cc

Source group: `group-007379-729c9fa6e128`
Grouped report: `Docs/researches/groups/group-007379-729c9fa6e128_research.md`

## `sources/mold/src/error.cc`

- Purpose: implements templated fatal/error/warning emitters for the active target.
- Important symbols/configuration:
  - prefix strings for mono vs ANSI-colored diagnostics;
  - `Fatal<E>` prefixes output and in the destructor emits, runs `cleanup()`, then `_exit(1)`;
  - `Error<E>` either marks `ctx.has_error` or downgrades to warning under `noinhibit_exec`;
  - `Warn<E>` respects `suppress_warnings` and upgrades to error under `fatal_warnings`.
- Dependencies: `mold.h` for `Context`, output helper types, and `cleanup()`.
- Integration role: central policy point for command-line diagnostic behavior.
- Risks: `Fatal` does real work in a destructor and terminates with `_exit`, so stack unwinding and normal shutdown do not happen; behavior is sensitive to `ctx.arg.*` flags.
- Study notes: only `MOLD_TARGET` is explicitly instantiated here.
