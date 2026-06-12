# Research: sources/ninja/src/jobserver.cc

## Purpose

Parses GNU Make `MAKEFLAGS` jobserver settings and validates whether the selected protocol is supported on the native platform.

## Important APIs/Data Structures

Important helpers are `GetPrefixedValue`, `GetFileDescriptorPair`, `Jobserver::Slot::GetExplicitValue`, `ParseMakeFlagsValue`, and `ParseNativeMakeFlagsValue`.

## Control Flow

Parsing splits the makeflags string on spaces/tabs, honors the initial `n` dry-run flag by disabling jobserver use, scans all arguments so the last jobserver setting wins, recognizes file-descriptor pairs, FIFO paths, and semaphore names, then native validation rejects unsupported modes.

## Dependencies

Depends on `jobserver.h`, `string_piece.h`, C string scanning, assertions, and STL vector.

## Integration Points

Feeds `Jobserver::Client::Create` in platform files and ultimately build scheduling slot acquisition.

## Risks

The parser intentionally recognizes unsupported pipe mode to report a clear native error. It assumes makeflags use `--jobserver-auth=value` style rather than separating option and value by spaces.

## Test/Build Signals

Covered by jobserver tests outside this listed set and by platform builds; signals include parsed `Config::mode`, `path`, and error strings for unsupported protocols.
