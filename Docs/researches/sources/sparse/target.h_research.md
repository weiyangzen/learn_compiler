# Research: sources/sparse/target.h

## Purpose
Declares the target ABI contract used by Sparse: global type/layout variables, `struct target`, exported target descriptors, target selection functions, and bit/byte conversion helpers.

## Important APIs/Data Structures
`struct target` holds machine id, bitness, endian and char flags, feature flags, type overrides, alternate bitness descriptors, builtins, and hooks for init, march parsing, predefinition, and asm constraints. It declares exported descriptors for every supported architecture plus `target_parse()`, `target_os()`, `target_config()`, and `target_init()`.

## Control Flow
Compilation units include this header to read or change ABI globals. `target.c` owns the lifecycle, while architecture-specific files fill `struct target` instances consumed by that lifecycle.

## Dependencies
Depends on `machine.h` for enums and forward-declares `struct asm_operand` and `struct builtin_fn`; many declarations use `struct symbol` from the broader Sparse symbol system.

## Integration Points
This is the shared boundary between command-line target selection, architecture descriptor files, preprocessing, parsing, type evaluation, and backend lowering.

## Risks
Global mutable ABI variables make initialization order visible across the whole process. Helper `array_element_offset()` aligns bit offsets using `bits_in_char`, so changes to char width semantics would have broad effects.

## Test/Build Signals
Any successful build of target-specific files checks this interface; ABI, architecture, and alignment validation files provide behavioral coverage.
