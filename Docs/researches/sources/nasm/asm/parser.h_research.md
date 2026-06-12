# Research: sources/nasm/asm/parser.h

## Purpose

`parser.h` is the public interface for NASM's source-line parser module. It exposes the functions needed by the assembler driver to parse one preprocessed line into an instruction object and to release parser-owned allocations after that instruction has been processed.

## Important APIs/data structures

- `insn *parse_line(char *buffer, insn *result, const int bits)` parses `buffer` using the current assembler globals and writes the result into the caller-owned `insn`.
- `void cleanup_insn(insn *instruction)` frees any dynamic data attached to the parsed instruction, primarily extended data operand chains.
- The header assumes `insn` is already declared by included NASM headers before this header is used; it does not include the definition itself.

## Control flow

There is no executable control flow in this header. Its role is compile-time coupling: files that need parser services include it, then call `parse_line()` during assembly and `cleanup_insn()` after instruction processing.

## Dependencies

`parser.h` depends on the surrounding NASM include order for the `insn` type. In practice, users include broader NASM headers such as `nasm.h`/`insns.h` before or alongside this header. The implementation is in `parser.c`.

## Integration points

- `nasm.c` includes this header and uses both exported functions in the main assembly pass loop.
- The returned `insn` structure is consumed by `assemble.c` through `process_insn()`.
- The cleanup function is part of the ownership contract between parser and assembler: the caller owns the `insn` object, but the parser may allocate nested data that must be released explicitly.

## Risks

- Because `parser.h` does not include the declaration of `insn`, include-order mistakes can produce compile failures in new users.
- The `parse_line()` signature exposes mutable `char *buffer`, reflecting scanner behavior; callers should not assume the buffer is immutable after parsing.
- Any new parser-owned dynamic fields added to `insn` must be covered by `cleanup_insn()` or the ownership contract will leak memory.

## Test/build signals

- A build signal is that `nasm.c` and any other parser consumers compile with this header after the relevant `insn` definition is visible.
- Runtime validation comes indirectly from assembly tests that parse lines and then clean them up without leaks or use-after-free errors.
