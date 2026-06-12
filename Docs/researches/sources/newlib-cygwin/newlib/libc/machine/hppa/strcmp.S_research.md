# Research: sources/newlib-cygwin/newlib/libc/machine/hppa/strcmp.S

## Purpose
This HPPA assembly file provides the machine-specific `strcmp` libc primitive. It replaces the generic C routine with code that exploits PA-RISC word loads, alignment handling, and delayed-branch scheduling for a common string operation.

## Important APIs/data structures
Exported API is `ENTRY(strcmp)`/`EXIT(strcmp)` from `DEFS.h`, with ABI arguments and return value in HPPA call registers. Local register aliases include `tmp1, s2word, tmp3, tmp7, s1word, save, tmp6, tmp5`. The important data model is byte strings packed into 32-bit words, plus masks generated with `zvdepi`, `extru`, `dep`, and control register 11 for shift counts.

## Control flow
It special-cases identical pointers and null input pointers, then compares aligned words when possible. Mismatched words fall through to byte extraction so the returned value is the signed byte difference required by strcmp. The file starts with ABI edge cases, computes low-address alignment, masks bytes before the logical start of unaligned strings, then runs a word loop. When a word mismatch or null-byte indication is observed, control falls into byte-by-byte extraction labels to produce the exact C result.

## Dependencies
It depends on HPPA assembler syntax, PA-RISC condition/nullification behavior, and the local `DEFS.h` macro layer for symbol entry/exit. It has no C-level includes beyond that macro header.

## Integration points
The integration point is the HPPA `newlib/libc/machine` selection that supplies this symbol instead of the generic string implementation. Callers see the standard libc contract, while the build must assemble it with an HPPA toolchain that understands the PA-RISC instructions used here.

## Risks
The main risks are alignment masking mistakes, off-by-one handling around null bytes and n limits, signed versus unsigned byte difference behavior, and reads past logical string boundaries caused by word-at-a-time probing. Delay-slot instructions are semantically significant and easy to break during maintenance.

## Test/build signals
Useful signals are successful HPPA assembly, symbol export for the expected libc name, and string tests covering equal strings, first-byte differences, unaligned inputs, empty strings, embedded limit stops, and null-termination/padding behavior where applicable.
