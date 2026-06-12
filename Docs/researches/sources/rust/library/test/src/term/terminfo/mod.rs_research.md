# Research: sources/rust/library/test/src/term/terminfo/mod.rs

## Purpose
Loads compiled terminfo entries and implements a `Terminal` using terminfo color/reset capabilities.

## Important APIs/data structures
`TermInfo` stores names, boolean capabilities, numeric capabilities, and string capabilities. `Error` reports missing TERM, malformed entries, or IO errors. `TerminfoTerminal<T>` stores color count, output writer, and parsed terminfo.

## Control flow
`TermInfo::from_env` reads `TERM`, falls back to MSYS data for mintty, and otherwise searches and parses a database entry. `TerminfoTerminal::fg` expands `setaf`; `reset` expands `sgr0`, `sgr`, or `op`.

## Dependencies
Depends on `parm::expand`, compiled parser, terminfo searcher, environment variables, buffered file IO, and the parent `Terminal` trait.

## Integration points
Constructed by `term::stdout` and used by pretty/terse formatters for colors.

## Risks
Missing or malformed terminfo disables pretty terminal support. Capability expansion errors surface as invalid-data IO errors. Miri uses simplified ANSI behavior.

## Test/build signals
Parser/searcher/parm submodule tests cover the main lower-level behavior.
