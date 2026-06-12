# Research: sources/nasm/travis/test/utf.asm

## Purpose
This fixture verifies NASM's built-in UTF conversion helpers and error diagnostics for invalid helper usage.

## Important APIs/Data Structures
It defines macro aliases `u`, `w`, `ul`, `wl`, `ub`, and `wb` for `__utf16__`, `__utf32__`, little-endian forms, and big-endian forms. It emits UTF text with `db`, `dw`, and `dd`, and uses the helpers inside register-immediate `mov` instructions.

## Control Flow
The normal path emits native, little-endian, and big-endian UTF-16/UTF-32 conversions for strings and single constants. Under `%ifdef ERROR`, it assembles intentionally invalid calls: non-string operands, empty argument positions, extra arguments, unclosed calls, and invalid byte sequences.

## Dependencies
It depends on NASM backtick string escape parsing, Unicode escape decoding, UTF helper functions, macro expansion, and immediate-size validation.

## Integration Points
The paired JSON defines a normal binary output test and a second `-DERROR` expected-failure test that compares diagnostics.

## Risks
UTF regressions can alter byte order, surrogate handling for `\U0001abcd`, or validation of invalid `\xff`. The error branch is sensitive to parser pass ordering and diagnostic text.

## Test/Build Signals
The normal test must produce `utf.bin`; the error test must fail as expected and match `utf-error.stderr`.
