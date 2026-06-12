# Research: sources/pahole/syscse.c

## Purpose
`syscse.c` implements `syscse`, a system-call sign/zero-extension wrapper generator. It scans functions with a configurable prefix, defaulting to `sys_`, and emits assembly wrappers that zero-extend unsigned integer parameters smaller than 64 bits before jumping to the original function.

## Important APIs/Data Structures
The file uses global `prefix`/`prefix_len`, `struct conf_fprintf conf`, and `struct conf_load conf_load`. Important helpers are `filter()`, `zero_extend()`, `emit_wrapper()`, `cu__emit_wrapper()`, and `cus__emit_wrapper()`. It consumes dwarves `struct function`, `struct parameter`, `struct base_type`, `struct tag`, and CU type lookup APIs.

## Control Flow
`main()` creates a CU set, parses `-p/--prefix`, loads files through `cus__load_files()`, and calls `cus__emit_wrapper()`. Each CU is scanned for functions whose names begin with the prefix and have parameters. `emit_wrapper()` walks parameters in register order, resolves their types, and when it finds unsigned base types of 8, 16, or 32 bits, emits a `wrap_<name>:` label once, prints the appropriate extension instruction, and finally jumps to the original symbol.

## Dependencies
The file depends on `argp`, assertions, standard C headers, and dwarves headers `dwarves.h` and `dutil.h`. It assumes a target assembly syntax with `$aN` argument registers and `sll`/`slw`/`slb` extension instructions.

## Integration Points
It shares the common dwarves loader and version hook. The RPM spec packages `syscse` as part of the utility suite. The command can be pointed at any supported debug-info file containing function prototype information.

## Risks
The emitted assembly is architecture-specific and hard-coded. Parameter-to-register mapping is a simple incrementing counter with no ABI handling for aggregate arguments, skipped registers, or stack parameters. The code checks `strncmp(base_type__name(...), "unsigned", 8)`, so type naming differences can change behavior.

## Test/Build Signals
A basic signal is running `syscse [-p PREFIX] FILE` and inspecting wrapper output. Build success requires access to function parameter iteration and base-type naming APIs from dwarves.
