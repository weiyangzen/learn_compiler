# Research: sources/newlib-cygwin/include/elf/rx.h

## Purpose
Defines RX ELF relocation numbers, CPU/e_flags values, string-instruction compatibility flags, and linker-relaxation addend encodings.

## Important APIs/Data Structures
Exports `elf_rx_reloc_type`, including direct data relocations, signed PC-relative forms, instruction-field forms, reversed-endian forms, Red Hat opcode/negative/diff/GP-relative/relaxation extensions, complex ABS relocations, and expression-operator relocations. Defines `EF_RX_CPU_RX`, `EF_RX_CPU_MASK`, ABI flags for 64-bit doubles, DSP, PID, ABI alignment, and string instruction use, plus `RX_RELAXA_*` addend bitfields for immediate/displacement/branch/alignment relaxation.

## Control Flow
No runtime code is implemented. Linker relaxation behavior is driven by relocation constants and addend bitmasks.

## Dependencies
Includes `elf/reloc-macros.h`.

## Integration Points
RX assembler, linker relaxation, GP-relative handling, ABI compatibility checks, and readelf relocation display use this file.

## Risks
The CPU flag comment notes a collision with other `E_FLAG_RX_*` values, so consumers need careful masking. Internal relaxation relocations must stay synchronized with target linker code.

## Test/Build Signals
Signals include RX target builds, relaxation coverage for immediate/displacement/branch cases, ABI flag merge tests, GP-relative tests, expression relocation tests, and readelf decoding.
