# Research: sources/yasm/libyasm/arch.h

## Purpose
`arch.h` defines the libyasm architecture module interface. It abstracts CPU/ABI-specific parsing, encoding, register/effective-address handling, fill patterns, and instruction creation behind a module vtable.

## Important APIs/Data Structures
Key enums are `yasm_arch_create_error`, `yasm_arch_insnprefix`, and `yasm_arch_regtmod`. Key structs are `yasm_arch_base`, `yasm_arch_machine`, and `yasm_arch_module`. The module vtable includes `create`, `destroy`, `get_machine`, `get_address_size`, `set_var`, parse checks for instructions/registers, fill access, int/float conversion, register printing, effective-address operations, and empty-instruction creation. Public wrapper macros/functions include `yasm_arch_create`, `yasm_arch_destroy`, `yasm_arch_set_var`, `yasm_arch_intnum_tobytes`, and others.

## Control Flow
The header defines a first-member base-struct convention: concrete architecture objects begin with `yasm_arch_base`, allowing wrapper macros to dispatch through `((yasm_arch_base *)arch)->module`. Creation dispatches through the selected module's `create` function and returns structured error codes for bad machine or parser selection.

## Dependencies
It depends on core libyasm types declared elsewhere: `yasm_arch`, `yasm_directive`, `yasm_bytecode`, `yasm_floatnum`, `yasm_intnum`, `yasm_effaddr`, and standard `FILE`/`uintptr_t`/`size_t` types provided through include order.

## Integration Points
Frontends use this API after selecting architecture modules. Parsers use the parse-check callbacks to identify architecture-specific identifiers. Object output and bytecode conversion use the int/float byte serialization hooks for endianness and relocation-sensitive checks.

## Risks
The macro wrappers perform unchecked casts and assume every architecture implementation starts with `yasm_arch_base`. Missing vtable entries will crash at runtime. Adding new architecture behavior changes a public ABI-style struct and requires all modules to update.

## Test/Build Signals
Tests should create architectures with valid and invalid machines/parsers, call `set_var("mode_bits", ...)`, encode integer and floating values, parse instructions/registers, and verify module lists in frontends. ABI-sensitive builds should compile all architecture modules after any vtable changes.
