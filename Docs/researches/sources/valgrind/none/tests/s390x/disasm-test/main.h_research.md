# Research: sources/valgrind/none/tests/s390x/disasm-test/main.h

## Purpose
This header defines the shared data model and cross-file APIs for the s390x `disasm-test` program. It is the contract between parsing opcode metadata, generating assembler tests, verifying disassembly/specification exceptions, and CLI utilities.

## Important APIs/Data Structures
`opnd_t` enumerates operand kinds: registers, memory forms, signed/unsigned integers, masks, PC-relative fields, and invalid operands. `opnd` stores operand name, kind, bit width, signedness, and optional allowed values. `opcode` stores opcode name, operands, operand count, and generated field count. `test_stats` reports generated tests and observed specification exceptions.

## Control Flow
The header has no direct control flow. It declares callbacks and helpers used by the driver: `verify_spec_exceptions()`, `generate_tests()`, opcode lookup/release functions, `run_unit_tests()`, `asm_detects_spec_exc()`, and allocation/string helpers.

## Dependencies
It has no included headers of its own and relies on consumers to include needed standard definitions. Attributes on `error()` and `fatal()` depend on GCC-compatible compiler support.

## Integration Points
Every disasm-test C module includes this shared contract, making it the main integration point for operand semantics and global configuration such as `gcc`, `gcc_flags`, and `objdump`.

## Risks
`allowed_values` uses a compact convention where element 0 is the count and remaining elements are values; misuse can cause bad generation. `num_fields` must match how complex memory operands expand in `generate.c`.

## Test/Build Signals
Successful compilation across all disasm-test modules validates that the struct and function declarations match implementations. Runtime unit tests exercise these shared contracts indirectly.
