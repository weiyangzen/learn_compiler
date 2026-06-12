# Research: sources/valgrind/VEX/priv/objdump/dis-init.c

## Purpose
`objdump/dis-init.c` initializes the reduced `disassemble_info` structure used by the embedded objdump-style disassembler code. It replaces upstream binutils initialization with a compact VEX-compatible setup.

## Important APIs/Data Structures
- Implements `init_disassemble_info(struct disassemble_info *info, void *stream, fprintf_ftype fprintf_func, fprintf_styled_ftype fprintf_styled_func)`.
- Initializes the reduced `disassemble_info` from `dis-asm.h`.
- Uses `__builtin_memset` instead of libc `memset`.

## Control Flow
The function clears the entire struct, stores the plain and styled fprintf callbacks, stores the stream pointer, and sets `print_address_func` to `0`. The upstream initialization path for BFD flavour, endian, memory readers, symbol callbacks, and display defaults is retained only inside `#if 0`.

## Dependencies
The file depends on `dis-asm.h`, which in turn depends on `stubs.h`. It intentionally avoids libc and BFD dependencies by using compiler builtins and the reduced local struct.

## Integration Points
`s390-dis.c` calls this initializer from `s390_disasm_init`, then fills `print_address_func` with its local PC-relative printer before decoding. The initialized callbacks route disassembler output into the VEX-backed `SFILE` buffer.

## Risks
Any consumer that assumes upstream defaults, especially `read_memory_func`, `memory_error_func`, endian fields, symbol fields, or a non-null `print_address_func`, will fail with this reduced initializer. The function clears all fields, so callers must explicitly set any optional callback before target code uses it.

## Test/Build Signals
The main build signal is that objdump-derived S390 files compile without full binutils headers. Runtime smoke tests should verify `s390_disasm` initializes once, writes output through the styled callback, and does not dereference a null address printer for branch operands after `s390_disasm_init` sets it.
