# Research: sources/ninja/src/util.h

## Purpose
This header declares Ninja's shared utility API and platform compatibility macros. It centralizes diagnostics, path handling, escaping, file IO, process/file descriptor helpers, spellchecking, terminal output cleanup, CPU/load queries, file replacement, and Windows error utilities.

## Important APIs/data structures
Important declarations include `Fatal`, `Warning`, `Error`, `Info`, `CanonicalizePath`, `GetShellEscapedString`, `GetWin32EscapedString`, `ReadFile`, `SetCloseOnExec`, `SpellcheckStringV`, `SpellcheckString`, `islatinalpha`, `StripAnsiEscapeCodes`, `GetProcessorCount`, `GetLoadAverage`, `GetWorkingDirectory`, `Truncate`, `ReplaceContent`, and `platformAwareUnlink`. Macros include `NORETURN`, `NINJA_FALLTHROUGH`, and MSVC portability aliases.

## Control flow
The header has no runtime flow, but it defines contracts that implementations follow: fatal diagnostics exit, read failures return negative errno-like values, canonicalization updates path length and slash bits, and replacement returns success with an error string on failure.

## Dependencies
On Windows it includes `win32port.h`; otherwise it includes `stdint.h`. It also uses standard `stdarg.h`, `string`, and `vector`.

## Integration points
This is a broad dependency used by subprocess implementations, tests, parsers, disk code, and user-facing tools. Windows-only declarations integrate with `subprocess-win32.cc` and other Win32 code through `Win32Fatal` and `FunctionCast`.

## Risks
Because this header is widely included, macro changes can affect many translation units. The `Fatal` no-return behavior encourages process termination rather than recoverable errors. Windows typedef and function aliases must remain compatible with old MSVC/MinGW environments.

## Test/build signals
`util_test.cc` validates several APIs. Successful cross-platform builds validate conditional macro paths and declarations against platform headers.
