# Research: sources/make/src/w32/subproc/w32err.c

## Purpose
Maps Windows `DWORD` error codes into printable strings for GNU Make diagnostics on Windows.

## Important APIs/Data Structures
The single exported API is `map_windows32_error_to_string(DWORD ercode)`, returning a pointer to a static `szMessageBuffer`. It seeds the buffer with `Error <code>`, rejects Winsock-range errors by calling `OS(fatal, ...)`, then calls `FormatMessage(FORMAT_MESSAGE_FROM_SYSTEM, ...)` and strips trailing CR/LF characters.

## Control Flow
The function initializes a fallback message, checks for unsupported Winsock error handling, asks Windows for the localized system message, trims line terminators in place, and returns the static buffer. There is no allocation and no caller-owned lifetime.

## Dependencies
Depends on `windows.h`, `makeint.h`, `w32err.h`, Windows `FormatMessage`, `wsprintf`, and Make's fatal diagnostic macro `OS`.

## Integration Points
Used by Windows OS and subprocess code when reporting failures from Win32 APIs such as semaphore creation/opening, waits, and jobserver operations.

## Risks
The return buffer is static and not thread-safe. The function deliberately treats Winsock errors as fatal instead of mapping them. The fixed 128-byte buffer may truncate long system messages. Message text can vary by OS language unless callers force locale elsewhere.

## Test/Build Signals
Compilation requires Windows headers. Runtime validation is visible through any Windows-path diagnostics that include `(Error <n>: <message>)`, especially jobserver semaphore failures in `w32os.c`.
