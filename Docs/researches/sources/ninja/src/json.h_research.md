# Research: sources/ninja/src/json.h

## Purpose
Declares the small JSON string escaping interface used by Ninja tools that emit JSON.

## Important APIs/Data Structures
- `std::string EncodeJSONString(const std::string& in)` returns JSON-escaped content without enclosing quotes.
- `void PrintJSONString(const std::string& in)` emits the same escaped content to `stdout`.

## Control Flow
The header has no executable control flow. It exposes two free functions with a deliberately narrow contract: escaping only string contents, not full JSON values.

## Dependencies
Includes `<string>` and has no project-level include dependencies. Implementation is in `json.cc`.

## Integration Points
Used by `ninja.cc` compilation database printers and tested by `json_test.cc`.

## Risks
The comments are part of the API contract: callers must not assume quotes are included. Misuse can produce invalid JSON if a caller forgets to wrap values or escapes an already-escaped string.

## Test/Build Signals
Header build coverage comes through any target that includes JSON support, especially the unit tests and `ninja -t compdb` code paths.
