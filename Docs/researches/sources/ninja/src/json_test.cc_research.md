# Research: sources/ninja/src/json_test.cc

## Purpose
Verifies the JSON string escaping helper against representative ASCII, special character, control character, and UTF-8 inputs.

## Important APIs/Data Structures
- `EncodeJSONString` is the only production API under test.
- GoogleTest `TEST(JSONTest, ...)` cases encode the expected contract.

## Control Flow
Each test calls `EncodeJSONString` with a fixed literal and compares the exact returned string. The UTF-8 case confirms non-control bytes pass through unchanged rather than being re-encoded.

## Dependencies
Depends on `json.h` and `test.h`. It does not interact with the filesystem or full Ninja state.

## Integration Points
Protects JSON output paths in `ninja.cc`, especially compilation database generation where malformed escaping would break external tooling.

## Risks
Tests are byte-oriented and do not validate complete JSON documents. They do not cover slash escaping, invalid UTF-8, or quote insertion because those are outside the helper's contract.

## Test/Build Signals
Passing `JSONTest.RegularAscii`, `EscapedChars`, `ControlChars`, and `UTF8` indicates the helper preserves its documented escaping behavior.
