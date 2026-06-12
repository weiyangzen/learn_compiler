# Research: sources/newlib-cygwin/winsup/cygwin/scripts/gentls_offsets

## Purpose
This Bash script generates assembler `.equ` constants for members of Cygwin's `_cygtls` class. It preprocesses `cygtls.h`, extracts public data members, asks the cross compiler to emit their `offsetof` values, and converts those values into offsets relative to `__CYGTLS_PADSIZE__`.

## Important APIs/Data Structures
- Positional arguments: input header and output offsets file.
- Environment variable `CXXCOMPILE` supplies the compiler/preprocessor command.
- Temporary assembly file `/tmp/${output_file}.$$`.
- Generated symbols use names like `_cygtls.member` and `_cygtls.member_p`.

## Control Flow
The script verifies `gawk`, preprocesses the header, and uses `gawk` to isolate member declarations in the first public section of `class _cygtls`. It emits a temporary C++ translation unit with `extern "C" const uint32_t __CYGTLS__name = offsetof(...)` declarations, compiles it to assembly, parses `.word`, `.long`, or `.space` values, and writes `.equ` directives adjusted by the start offset. It finally checks `_cygtls.context_p` for 16-byte alignment and deletes the output on failure.

## Dependencies
It depends on Bash, `gawk`, `awk`, `CXXCOMPILE`, `winsup.h`, `cygtls.h`, compiler assembly syntax, and stable `_cygtls` class formatting. It uses `/tmp` and trap cleanup.

## Integration Points
The generated `tlsoffsets` file is consumed by hand-written assembly such as the signal front-end code produced by `gendef`. It keeps C++ TLS layout and assembly constants synchronized.

## Risks
The parser is formatting-sensitive and only reads a specific public section. Complex declarations, macros that preprocess unexpectedly, or assembler syntax changes can produce wrong offsets. The 16-byte context alignment check is a hard ABI signal; bypassing it would risk signal/context save corruption.

## Test/Build Signals
A valid build signal is a generated offsets file containing expected `_cygtls.*` and `_cygtls.*_p` equations plus a zero alignment modulo for `context_p`. Tests should include fixture classes with pointer members, arrays, function pointers, and alignment-sensitive fields.
