# Research: sources/newlib-cygwin/libgloss/mips/nullmon.c

## Purpose
Provides a null monitor environment for tests or bare execution where no ROM monitor services are available.

## Important APIs/Data Structures
Defines `BOARD_MEM_SIZE` defaulting to `0x100000`, local `struct s_mem`, `get_mem_info`, and stub `read`, `close`, and `write`.

## Control Flow
`get_mem_info` computes available memory as `BOARD_MEM_SIZE - (_end - _ftext)`, using linker-defined text/end symbols. The syscall stubs return fixed placeholder values: `read` and `write` return `0`, `close` returns `-1`.

## Dependencies
Depends on linker symbols `_ftext` and `_end`, normally from `nullmon.ld`. No standard headers are included.

## Integration Points
Linked instead of monitor-specific files to satisfy libgloss symbols for CPU-focused tests, especially GDB testsuite-style programs that should not rely on board firmware.

## Risks
The syscall stubs do not set `errno` and do not perform I/O. Memory size is only approximate and can underflow if linker symbols are outside the assumed board memory window.

## Test/Build Signals
Link a minimal program against the null monitor and ensure no unresolved monitor service symbols remain. Runtime expectations should avoid real input/output.
