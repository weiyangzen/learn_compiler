# Research: sources/rust/library/test/src/term/terminfo/searcher.rs

## Purpose
Finds filesystem paths for compiled terminfo database entries.

## Important APIs/data structures
Single public helper `get_dbpath_for_term(term: &str) -> Option<PathBuf>`.

## Control flow
The function collects search directories from `TERMINFO`, then `TERMINFO_DIRS`, or defaults including `~/.terminfo`, `/etc/terminfo`, `/lib/terminfo`, `/usr/share/terminfo`, and Haiku's path. It searches both first-character and hex first-character subdirectories.

## Dependencies
Depends on `std::env`, `std::fs`, and `PathBuf`.

## Integration points
`TermInfo::from_name` calls this before parsing a terminfo file.

## Risks
Does not support hashed terminfo databases. Environment-controlled paths can change behavior across hosts. Empty term names return `None`.

## Test/build signals
`searcher/tests.rs` checks path construction behavior with controlled environment assumptions.
