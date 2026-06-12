# Research: sources/nasm/autoconf/helpers/install-sh

## Purpose
Portable install script used when a platform lacks a suitable BSD/GNU `install` command.

## Important APIs/data structures
Shell variables define overrideable commands (`CHGRPPROG`, `CHMODPROG`, `CPPROG`, `MKDIRPROG`, etc.), desired mode, directory mode, backup suffix, source/destination state, and copy-on-change behavior.

## Control flow
Parses install options, distinguishes directory creation from file installation, validates target modes and destinations, creates needed directories, copies/moves files, optionally strips/chowns/chgrps/chmods, and handles backups.

## Dependencies
Bundled Automake helper with scriptversion `2020-11-14.01`. Uses POSIX shell and standard file utilities.

## Integration points
Selected by `AC_PROG_INSTALL` in `configure.ac` and used by generated Makefiles during `make install`.

## Risks
Permission, ownership, and backup behavior vary by platform and user privileges. Copy-on-change must preserve expected timestamps for incremental installs.

## Test/build signals
`make install DESTDIR=...` exercises this helper when selected. Option-level smoke tests should cover `-d`, `-m`, `-C`, `-t`, and `-T`.
