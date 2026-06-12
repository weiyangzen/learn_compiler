# Research: sources/newlib-cygwin/install-sh

## Purpose
Provides a portable Automake install helper script for copying files or creating directories during `make install` on systems where native `install` behavior varies.

## Important APIs/Data Structures
The script parses options such as `-c`, `-C`, `-d`, `-g`, `-m`, `-o`, `-s`, `-t`, `-T`, and `--help/--version`. Internal variables include `src`, `dst`, `dir_arg`, `dst_arg`, `mkdirprog`, `stripprog`, `chgrpcmd`, `chmodcmd`, `chowncmd`, and `mvcmd`.

## Control Flow
It parses options, validates directory versus file mode, resolves source/destination arguments, creates destination directories as needed, copies or moves temporary files, applies ownership/group/mode/strip commands, and exits with failure on invalid argument combinations.

## Dependencies
Shell utilities include `mkdir`, `cp`, `mv`, `rm`, `strip`, `chgrp`, `chmod`, and `chown`, with environment overrides such as `MKDIRPROG` and `DOITPROG`.

## Integration Points
Invoked by generated Makefiles from Automake/configure install targets. It is a build-system compatibility script rather than project runtime code.

## Risks
Portability behavior is sensitive to shell quoting, path names, and platform utility flags. Ownership changes may fail for unprivileged users. The script must remain executable.

## Test/Build Signals
Install tests should cover file install, directory creation, target-directory mode, compare-before-copy mode, strip mode, permission mode, paths with spaces, and non-root ownership failures.
