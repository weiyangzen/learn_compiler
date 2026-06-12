# Research: sources/yasm/modules/arch/lc3b/lc3barch.c

## Purpose
Implements the LC-3b architecture module descriptor and architecture-level callbacks.

## Important APIs/Data Structures
Important APIs/callbacks include `lc3b_create`, `lc3b_destroy`, `lc3b_get_machine`, `lc3b_get_address_size`, `lc3b_get_fill`, `lc3b_get_reg_size`, `lc3b_reg_print`, `lc3b_floatnum_tobytes`, `lc3b_ea_create_expr`, `yasm_lc3b__ea_destroy`, and exported `yasm_lc3b_LTX_arch`.

## Control Flow
Creation accepts only machine `lc3b` and parser `nasm`, allocates a base arch, and returns it. The module reports 16-bit addresses, 2-byte minimum instruction size, zero-byte fill patterns for even lengths, 16-bit registers, no floating-point support, and effective-address wrappers around `yasm_value` displacement storage.

## Dependencies
Depends on `util.h`, `libyasm.h`, `lc3barch.h`, allocation, value, error, and module registration types.

## Integration Points
Integrates LC-3b with the generic Yasm architecture interface so parsers and object formats can ask about registers, fills, effective addresses, and integer/float output.

## Risks
Risks include accepting only NASM parser, unsupported `set_var`, illegal odd fill sizes, and EA size initialized to zero until later bytecode handling.

## Test/Build Signals
Build signal is module compilation and registration. Test signal is LC-3b assembly using registers, fills, and immediate output without architecture creation errors.
