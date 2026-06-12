# Research: sources/valgrind/none/tests/s390x/disasm-test/objdump.h

## Purpose
This header defines the objdump parsing interface and data structures for the s390x `disasm-test` helper.

## Important APIs/Data Structures
`MARK` is the marker instruction mnemonic used to bound generated test instructions, currently `csch`. `FUNCTION` names the generated function to parse, currently `main`. `objdump_line` stores address, instruction length, up to six instruction bytes plus one extra zero byte, and a pointer to disassembled text. `objdump_file` owns the mutable file buffer and parsed line array. The exported APIs are `read_objdump()` and `release_objdump()`.

## Control Flow
The header itself has no control flow. It defines constants and shapes consumed by `objdump.c` and verification code.

## Dependencies
The header does not include other headers. Consumers need standard definitions for pointer types and must link with `objdump.c`.

## Integration Points
It connects `generate.c`, which emits marker instructions, with `objdump.c`, which uses the same marker to slice the disassembly region. The extra byte in `insn_bytes` supports VEX decoder peeking.

## Risks
Changing `MARK` requires the generator and parser expectations to remain aligned and the marker mnemonic must be legal and recognizable in objdump output. The six-byte maximum instruction size is s390x-specific.

## Test/Build Signals
Successful builds show the struct contract matches parser and verifier use. Runtime parsing should produce instruction lines bounded by the marker without out-of-bounds decoder reads.
