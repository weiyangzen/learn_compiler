# Research: sources/valgrind/none/tests/amd64/crc32.c

## Purpose

This file tests SSE4.2 `crc32` instruction variants against a software CRC32C implementation. It covers byte, word, long, and quadword register forms, memory forms with multiple alignments, and a destination-width corner case.

## Important APIs/Data Structures

- Integer aliases: `UInt`, `ULong`, `UChar`, and `UShort`.
- Software reference functions: `do_s_crc32b`, `do_s_crc32w`, `do_s_crc32l`, and `do_s_crc32q`.
- Hardware instruction wrappers: `do_h_crc32b`, `do_h_crc32w`, `do_h_crc32l`, and `do_h_crc32q`.
- Memory wrappers: `do_h_crc32b_mem`, `do_h_crc32w_mem`, `do_h_crc32l_mem`, and `do_h_crc32q_mem`.
- Test drivers: `try_simple()`, `try_mem()`, and `try_misc()`.
- `NMEM` defines the 1000-byte memory buffer size for alignment coverage.

## Control Flow

`main()` runs `try_simple()`, `try_mem()`, and `try_misc()`. `try_simple()` compares software and hardware CRC results for fixed scalar inputs. `try_mem()` allocates a byte buffer, fills it with a deterministic pattern, and iterates through byte, word, long, and quadword memory loads at supported misalignments. `try_misc()` checks whether `crc32b` into a 64-bit destination and a 32-bit destination leave the expected high bits in `%rax`.

## Dependencies

- Includes `<stdlib.h>` and `<stdio.h>`.
- Requires GNU inline assembly and CPU/toolchain support for `crc32b`, `crc32w`, `crc32l`, and `crc32q` mnemonics.
- Uses dynamic allocation via `malloc` and `free`.

## Integration Points

- Standalone amd64 executable test for Valgrind's SSE4.2 CRC32 instruction decoding and semantics.
- The software implementation supplies an in-file reference for register-form scalar cases.
- Memory-form loops stress address translation and unaligned memory access behavior.

## Risks

- The memory tests print only hardware CRC values; their correctness depends on stable expected-output baselines rather than direct in-file software comparison.
- `try_mem()` casts misaligned byte pointers to wider integer pointer types, which is intentional for the instruction test but architecture-specific.
- The test requires a processor or emulator path that supports CRC32 instructions.
- Inline assembly constraints pin operands to `%esi/%rsi` and `%ecx/%rcx`; changes can easily alter tested encodings.

## Test/Build Signals

- Build signal: assembler accepts the CRC32 mnemonics in amd64 mode.
- Runtime signal: `try_simple()` prints paired software/hardware hex values for `b`, `w`, `l`, and `q`; memory tests print per-width misalignment CRCs; `try_misc()` prints two `%rax` values.
- Failure signal: mismatched scalar pairs, crashes on misalignment, or unexpected high-bit behavior indicate decode or semantic regressions.
