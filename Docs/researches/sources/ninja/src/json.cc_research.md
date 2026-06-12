# Research: sources/ninja/src/json.cc

## Purpose
Implements lightweight JSON string escaping for Ninja outputs such as compilation databases without adding a full JSON library.

## Important APIs/Data Structures
- `EncodeJSONString(const std::string&)` returns escaped text without surrounding quotes.
- `PrintJSONString(const std::string&)` writes the encoded text to `stdout`.
- A local hex digit table formats low control characters as `\u00xx`.

## Control Flow
`EncodeJSONString` reserves output capacity, scans each byte, emits named escapes for backspace, form feed, newline, carriage return, and tab, emits Unicode escape syntax for other bytes below `0x20`, escapes backslash and double quote, and copies every other byte unchanged.

## Dependencies
Depends only on `json.h`, C stdio, and `std::string`. It treats UTF-8 bytes outside the JSON control range as already valid string data.

## Integration Points
`ninja.cc` uses this module when printing JSON compilation database fields for directory, command, file, output, and related strings.

## Risks
The function operates on `char`; signed-char platforms make the control-character branch safe for ASCII controls but do not validate UTF-8. Callers must add enclosing quotes and surrounding JSON syntax correctly.

## Test/Build Signals
`json_test.cc` covers regular ASCII, quote/backslash/control escapes, and pass-through UTF-8 bytes. Compilation database tool output is the main integration signal.
