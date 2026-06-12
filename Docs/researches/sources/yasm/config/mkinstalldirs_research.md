# Research: sources/yasm/config/mkinstalldirs

## Purpose
`mkinstalldirs` creates installation directory hierarchies for Automake-based builds. It is a portability fallback for `mkdir -p`, including support for optional directory modes.

## Important APIs/Data Structures
The script exposes command-line flags `-h`, `--help`, `--version`, `-m MODE`, `--`, and one or more directory operands. Internal state is held in `errstatus`, `dirmode`, `IFS`, `pathcomp`, and `lasterr`.

## Control Flow
Argument parsing handles help/version/mode first, then skips already-existing directories. If GNU `mkdir -p` is available, it delegates via `exec mkdir -p -- "$@"`, optionally with `-m`. If not, it iterates each requested path component manually, creates missing components one at a time, applies `chmod` when requested, and records the last failing status.

## Dependencies
It depends on `/bin/sh`, `mkdir`, `rmdir`, `chmod`, and basic test expressions. The GNU `mkdir --version` probe is intentionally used to avoid Solaris 8 parallel `mkdir -p` behavior.

## Integration Points
Automake-generated installation rules call this helper when installing headers, binaries, manpages, and other generated files. In this subset, it supports install paths declared by the frontend and libyasm build files.

## Risks
Manual path splitting changes `IFS` and must restore it correctly. Directory names beginning with `-` are prefixed with `./`, but unusual names with embedded newlines or shell-sensitive characters remain a portability concern. Mode application is not atomic with directory creation in the fallback path.

## Test/Build Signals
Useful checks are `make install DESTDIR=...` into a clean tree, repeated installs into an existing tree, `-m` mode creation, parallel install jobs, and installation into relative paths beginning with dash-like components.
