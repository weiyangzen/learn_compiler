# Research: sources/newlib-cygwin/ar-lib

## Purpose
`ar-lib` is an Automake helper that adapts Unix-style `ar` actions to Microsoft `lib.exe`. It lets build systems issue archive operations through a GNU `ar`-like interface while targeting Windows archive tooling.

## Important APIs/data structures
The command-line contract is `ar-lib PROGRAM ACTION ARCHIVE [MEMBER...]`. Internal state is held in shell variables such as `AR`, `action`, `archive`, `orig_archive`, and boolean action flags `delete`, `extract`, `list`, `quick`, `replace`, `index`, and `create`. Helper functions are `func_error`, `func_file_conv`, and `func_at_file`.

## Control flow
The script parses help/version, extracts the real archive program, absorbs supported `lib.exe` options, canonicalizes the archive path, decodes action letters, validates that exactly one archive operation is requested, then dispatches to delete, extract, replace/quick-create, or list behavior. Member names can come directly from arguments or from `@FILE`.

## Dependencies
It depends on a POSIX shell, `uname`, `sed`, `cat`, and optional Windows path converters `cygpath`, `winepath`, or `cmd`. The wrapped program must behave like Microsoft `lib.exe` and accept `-NOLOGO`, `-REMOVE`, `-EXTRACT`, `-LIST`, and `-OUT`.

## Integration points
Automake-generated makefiles use this helper when `AR` is a Microsoft archive tool. It bridges configure-detected archive commands and portable library build rules.

## Risks
Path conversion is host-sensitive, `@FILE` contents are evaluated by the shell, and some Unix `ar` modifiers such as update/verbose are intentionally ignored. Unsupported action combinations fail at runtime.

## Test/build signals
Signals include successful static library creation, listing, extraction, and deletion in Windows-hosted builds. Failures usually appear as `ar-lib:` diagnostics or nonzero exits from the wrapped archive program.
