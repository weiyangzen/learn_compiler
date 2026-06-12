# Research: sources/yasm/modules/objfmts/elf/elf.h

## Purpose
This header defines ELF constants, enums, internal data structures, and helper function prototypes shared by the ELF object-format implementation and machine handlers.

## Important APIs/Data Structures
Public typedefs cover ELF addresses, offsets, sizes, section info, file types, machine IDs, magic bytes, version, identification indexes, OS ABI, class, data encoding, section types, section flags, section indexes, symbol binding/type/visibility, and relocation types for i386 and x86-64. Under `YASM_OBJFMT_ELF_INTERNAL`, it defines structure layouts for `elf_secthead`, `elf_reloc_entry`, `elf_strtab_entry`, and `elf_symtab_entry`, plus size/alignment macros and ELF packing macros.

## Control Flow
This header has no runtime control flow. It controls compile-time visibility: machine handlers and ELF helper code define `YASM_OBJFMT_ELF_INTERNAL` to access internal structures, while external users get declarations and helper prototypes.

## Dependencies
The header uses Yasm types such as `yasm_symrec`, `yasm_section`, `yasm_intnum`, `yasm_expr`, and associated-data callbacks. It also relies on queue macros such as `STAILQ_HEAD`.

## Integration Points
`elf.c`, `elf-objfmt.c`, `elf-machine.h`, and all listed ELF machine handlers include this header. The function prototypes form the contract between object-format orchestration and shared ELF helper code.

## Risks
Many constants are ABI-level values; wrong numeric values would silently corrupt object files. The internal structures expose ownership-sensitive pointers such as symbol names, size expressions, relocation addends, and section symbols. The `ELF64_R_INFO` macro uses a long-sized shift expression, so machine-specific writers sometimes serialize high/low halves directly instead.

## Test/Build Signals
Compile success across all ELF sources validates declarations and internal structure visibility. Object comparison tests validate constants indirectly through header, section, symbol, and relocation bytes.
