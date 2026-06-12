# Research: sources/valgrind/VEX/priv/s390_disasm.h

## Purpose
`s390_disasm.h` declares the S390 disassembly helper exposed by the embedded objdump-derived decoder.

## Important APIs/Data Structures
- Declares `HChar *s390_disasm(const UChar *, Int);`.
- The first argument points to instruction bytes.
- The second argument controls mnemonic padding in the implementation.

## Control Flow
The header has no executable flow. Callers pass instruction bytes and a padding flag; the implementation returns a pointer to a static formatted string or `NULL` on decode failure.

## Dependencies
It includes `libvex_basictypes.h` for `HChar`, `UChar`, and `Int`. The implementation lives in `objdump/s390-dis.c`.

## Integration Points
S390-specific tracing or diagnostics can include this header to print decoded instruction text without depending directly on objdump internals. The function is implemented on top of `s390-opc.c` tables and the reduced `disassemble_info` callback layer.

## Risks
The implementation returns a static buffer that is overwritten on the next call, so callers must not retain it across subsequent calls. The API does not accept a byte length; the implementation assumes enough bytes are available for the instruction-length calculation and matching. A `NULL` return must be handled for unknown instructions.

## Test/Build Signals
Build signals include successful linkage with `objdump/s390-dis.c` and opcode tables. Runtime signals include non-null output for known S390 opcodes, `NULL` for invalid opcodes, and stable padded/unpadded mnemonic behavior.
