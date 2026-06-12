# Research: sources/nasm/include/opflags.h

## Purpose
`opflags.h` defines the 64-bit operand classification bitmask system used by instruction templates, parser operands, assembler matching, and disassembler register/memory formatting.

## Important APIs/Data Structures
- Bit ranges represent operand type, modifiers, register class, subclass, size, and register-set count.
- Core type flags include `REGISTER`, `IMMEDIATE`, `REGMEM`, and `MEMORY`.
- Size and modifier flags include `BITS8` through `BITS512`, `FAR`, `NEAR`, `SHORT`, `ABS`, `TO`, `COLON`, and `STRICT`.
- Register/memory class macros cover GPRs, segment registers, FPU, MMX/XMM/YMM/ZMM, opmask, bounds, control/debug/test, AMX tile, memory offsets, IP-relative memory, VSIB memory, and immediate subclasses.
- Inline helpers: `is_class`, `is_register`, and `is_reg_class`.

## Control Flow
There is no runtime control flow beyond inline bitmask tests. The central rule is that an operand belongs to a class when `(class & ~operand) == 0`.

## Dependencies
It includes `compiler.h`, `tables.h`, and `regs.h` for flag types, generated register flags, and register enum ranges.

## Integration Points
`disasm.c` uses opflags to choose registers, validate candidate templates, decide operand formatting, and handle EVEX broadcast/decorator output. `insns.h` stores opflags in every instruction template.

## Risks
Bit allocation is finite and documented by `OPFLAGS_USED_BITS`. Macro mistakes can create self-referential or overlapping classes; for example class definitions must not conflict across type, subclass, and size fields. Generated register flags must match these definitions exactly.

## Test/Build Signals
Instruction table generation and full assembly/disassembly tests validate most usage. Focused tests should cover `is_class` relationships for register classes, memory classes, special immediates, and size modifiers.
