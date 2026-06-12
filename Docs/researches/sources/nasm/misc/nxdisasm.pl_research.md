# Research: sources/nasm/misc/nxdisasm.pl

## Purpose
Disassembles object/executable sections by combining `objdump` metadata with `ndisasm`, adding symbolic labels and address annotations.

## Important APIs/Data Structures
Uses `@sections` sorted by load address and `@symbols` as address-indexed symbol lists. Key routines are `find_sym`, `sym_str`, `print_symbols`, `parse_objdump`, `postprocess_ndisasm`, and `disasm`.

## Control Flow
Parses `objdump -wht` output for loadable code sections and symbols, adds fallback section symbols, sorts symbols by priority, runs `ndisasm` for each code section with offset/origin/size options, and annotates numeric operands that resolve to known symbols.

## Dependencies
Requires Perl, `objdump`, and `ndisasm`; command paths can be overridden with `OBJDUMP` and `NDISASM`. It expects binutils output formats.

## Integration Points
Developer diagnostic tool for NASM disassembly quality and object inspection. It passes remaining command-line options through to `ndisasm`.

## Risks
Binary search in `find_sym` assumes populated sorted symbols and can behave poorly around edge cases. Regex parsing may fail on non-binutils formats or localized output.

## Test/Build Signals
Run against a known ELF/COFF object and check section headers, symbol markers, and `ndisasm` exit status. No normal build target depends on it.
