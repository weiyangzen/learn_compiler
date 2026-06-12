# Research: sources/rust/src/etc/completions/x.sh

## Purpose

This Bash completion script provides command and option completions for Rust's `x` bootstrap wrapper. It maps the command line currently being edited into an internal command state such as `x__build`, `x__test`, or `x__perf__benchmark`, then fills Bash's `COMPREPLY` with valid flags, subcommands, file paths, directory suggestions, or value placeholders for that state.

The file is generated-style shell code and is intentionally broad: it covers the top-level `x` command, short aliases such as `b`, `c`, `d`, `r`, and `t`, full subcommands such as `build`, `check`, `doc`, `run`, and nested `perf` subcommands.

## Important APIs/Data Structures

- `_x()` is the completion entry point. It reads Bash completion globals `COMP_WORDS` and `COMP_CWORD`, then writes suggestions to `COMPREPLY`.
- `cmd` is an internal state string. The first scan over `COMP_WORDS` advances it from empty to `x`, then to command-specific states.
- `opts` is a space-delimited completion vocabulary for the active command. It includes common bootstrap flags and command-specific flags such as `--timings`, `--test-args`, `--pass`, `--target-triple`, and `--rustc-args`.
- `compgen -W` produces word completions from `opts`; `compgen -f` is used for path-like arguments.
- `compopt` is used when Bash 4 or newer is available to set filename, directory, and no-space behavior.
- Repeated `case "${prev}" in ... esac` blocks define completions for option values, including enumerated values for `--warnings`, `--color`, `--ci`, and `--pass`.

## Control Flow

The function initializes current word, previous word, and empty completion state. It then loops over every token in `COMP_WORDS`, matching `(current-state, token)` pairs to decide which command state applies. For example, top-level `build` and alias `b` both select `x__build`, while `perf benchmark` selects `x__perf__benchmark`.

After state detection, a large `case "${cmd}"` block chooses the option vocabulary and argument handling for that state. Each command block first returns option completions if the current word starts with `-` or if completion is at the command's first positional slot. If not, it dispatches on `prev` so options that expect arguments can provide either filename completion, directory completion, enum values, or a no-space placeholder.

If no special argument rule matches, the block falls back to `compgen -W "${opts}" -- "${cur}"`. The file ends by registering the function with Bash completion for `x`.

## Dependencies

- Bash programmable completion variables and commands: `COMP_WORDS`, `COMP_CWORD`, `COMPREPLY`, `compgen`, and `complete`.
- Optional Bash 4+ `compopt` features for `filenames`, `plusdirs`, and `nospace`.
- The Rust bootstrap CLI option model. This script must stay synchronized with the real `x`/bootstrap command line surface.

## Integration Points

- Used by developers who source Rust's completion files in interactive Bash shells.
- Mirrors related completion files in the same directory for other shells.
- Integrates with the bootstrap command interface rather than invoking any Rust code directly.
- Affects usability of command discovery and argument entry for `x.py`/`x` workflows.

## Risks

- The file is long and repetitive, so stale generated content can silently omit new bootstrap flags or keep removed ones.
- Several states are intentionally duplicated for aliases, but duplication raises drift risk when one command block changes and the alias block does not.
- Path completions that temporarily modify `IFS` must restore it correctly; failures would affect later completion behavior in the shell session.
- The state scanner does not parse quoting or option semantics deeply. It uses the token sequence, so unusual argument ordering can produce best-effort rather than perfect completions.
- Many argument-valued options return `"${cur}"` with `nospace`, which avoids incorrect value enumeration but gives minimal help.

## Test/Build Signals

- There is no direct unit-test hook in this file.
- Practical validation is interactive: source the script in Bash and check completions for top-level commands, aliases, nested `perf` commands, enum-valued options, path-valued options, and directory-valued options.
- Build health is tied to the generator or bootstrap metadata that produced this script. A mismatch with the real `x` CLI is the main signal to regenerate or update it.
