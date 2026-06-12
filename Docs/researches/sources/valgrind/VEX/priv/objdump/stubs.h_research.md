# Research: sources/valgrind/VEX/priv/objdump/stubs.h

## Purpose
`objdump/stubs.h` supplies the minimal binutils/BFD-like definitions needed to compile the embedded objdump disassembler sources inside VEX without including the full binutils header stack.

## Important APIs/Data Structures
- Defines `bool`, `true`, and `false` using C `_Bool` and integer constants.
- Typedefs `bfd_byte` as `unsigned char`, `bfd_vma` as `unsigned long long`, and `size_t` as `unsigned long`.
- Defines printf-format attributes `ATTRIBUTE_FPTR_PRINTF_2` and `ATTRIBUTE_FPTR_PRINTF_3`.
- Defines `ATTRIBUTE_UNUSED`.
- Provides `NULL` if it is not already defined.

## Control Flow
There is no runtime control flow. The file only affects compilation and type checking for objdump-derived sources.

## Dependencies
The file intentionally has no includes. It is included by `dis-asm.h` and `s390-opc.c`.

## Integration Points
This header is the boundary between VEX and imported binutils code. `dis-asm.h` uses its callback attributes and BFD scalar types, while S390 opcode/disassembly code uses `bfd_byte`, `bfd_vma`, `bool`, and attribute macros.

## Risks
The local typedefs may diverge from platform or upstream binutils definitions. Redefining `bool` manually is only safe for C compilation paths that do not already include `<stdbool.h>`. The `size_t` typedef assumes `unsigned long`, matching VEX's initialization assertion expectations but not necessarily every C environment. Upstream code requiring more BFD types will not compile until this stub is expanded.

## Test/Build Signals
The main signal is clean compilation of objdump-derived files without system binutils headers. Warnings about redefined `bool`, `size_t`, `NULL`, or format attributes would indicate include-order drift. Runtime behavior should be checked indirectly through S390 disassembly tests.
