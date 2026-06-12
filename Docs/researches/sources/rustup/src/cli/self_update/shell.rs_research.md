# Research: sources/rustup/src/cli/self_update/shell.rs

## Purpose

`shell.rs` models Unix shell integration for rustup installation. It detects available shells, chooses rc/profile files, writes shell-specific env scripts, and builds post-install source commands.

## Important APIs and Data Structures

- `UnixShell` is the trait for shell detection, rcfile discovery, update targets, env script selection, Cargo home formatting, source command formatting, and script writing.
- `ShellScript` pairs static content with output file name.
- `enumerate_shells()` covers POSIX, Bash, Zsh, Fish, Nushell, Tcsh, PowerShell, and Xonsh.
- Public helpers include `build_source_env_lines()`, `get_available_shells()`, and `legacy_paths()`.
- Shell-specific structs implement rcfile and source-command behavior.

## Control Flow

Install code calls `get_available_shells()`, which enumerates shell implementations and filters by each shell's `does_exist()` heuristic. For each available shell, `update_rcs()` chooses profile files to amend and `env_script()` selects the env file to write. `build_source_env_lines()` groups shells that share the same source command for concise post-install output.

Each shell has distinct behavior: POSIX always targets `.profile`; Bash updates existing bash profiles; Zsh handles `ZDOTDIR` and `.zshenv`; Fish, Nushell, and Xonsh prefer XDG config paths; Tcsh chooses `.tcshrc` or `.cshrc`; PowerShell targets user profile files under `.config/powershell`.

## Dependencies

The module depends on `Process`, parent-module utilities for file writing and command lookup, shell env templates such as `env.sh`, `env.fish`, `env.nu`, `env.tcsh`, `env.ps1`, and `env.xsh`, plus standard path handling.

## Integration Points

`self_update.rs` uses this module to preview profile files and generate post-install commands. `unix.rs` uses it to add and remove source lines and clean legacy PATH modifications.

## Risks

Shell detection is heuristic and may update files for shells the user does not actively use, or miss custom startup arrangements. Non-Unicode Cargo home paths are rejected. Zsh `ZDOTDIR` resolution may need to execute `zsh`. Source-line matching during cleanup is string-sensitive, so changes to formatting can affect uninstall behavior.

## Test and Build Signals

Signals include unit tests for each shell's rcfile selection, XDG and home fallback behavior, source command grouping, non-Unicode path failures, env script rendering, and install/uninstall round trips that add then remove profile source lines.
