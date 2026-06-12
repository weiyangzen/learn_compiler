# Research: sources/newlib-cygwin/include/dis-asm.h

## Purpose
This header defines the public interface between libopcodes disassemblers and callers. It standardizes target metadata, memory callbacks, symbol/address callbacks, output functions, per-instruction result reporting, and target-specific disassembler entry points.

## Important APIs/Data Structures
Core types are `fprintf_ftype`, `enum dis_insn_type`, `struct disassemble_info`, and `disassembler_ftype`. `disassemble_info` carries target flavor/arch/mach/endian values, symbols, section, private data, memory readers, printers, output formatting, relocation needs, decoded branch/data-reference results, and target options. It declares many `print_insn_*` functions, target option helpers, `disassembler(bfd *)`, `disassemble_init_for_target`, `buffer_read_memory`, `perror_memory`, `generic_print_address`, `generic_symbol_at_address`, `generic_symbol_is_valid`, and `init_disassemble_info`.

## Control Flow
Callers initialize `disassemble_info`, set architecture and callbacks, choose a disassembler directly or via `disassembler(bfd *)`, then call the returned `disassembler_ftype` for each address. The disassembler reads bytes through `read_memory_func`, prints through `fprintf_func`, and may set branch/data metadata in `insn_info_valid`, `insn_type`, `target`, and related fields.

## Dependencies
The header includes `<stdio.h>` and `bfd.h`, and depends on BFD types such as `bfd`, `bfd_vma`, `bfd_byte`, `asection`, `asymbol`, `enum bfd_architecture`, and `enum bfd_endian`.

## Integration Points
Objdump, GDB, and other binary tools use this interface to disassemble buffers or BFD-backed sections. Architecture-specific opcodes modules implement the declared `print_insn_*` functions and may use target option parsers/printers.

## Risks
`disassemble_info` is a broad ABI surface; missing initialization can leave callbacks or target metadata invalid. Some fields are advisory or only set by some disassemblers, so callers must check `insn_info_valid`. Mixed-endian targets need both `endian` and `endian_code` set correctly.

## Test/Build Signals
Signals include successful libopcodes builds, objdump disassembly tests for each declared target, buffer-read error path tests, target-option usage output, and branch metadata tests for decoders that support it.
