# Research: sources/yasm/modules/arch/x86/x86arch.c

## Purpose
This file implements the loadable Yasm x86 architecture module. It creates and destroys x86 architecture state, handles machine/parser selection, exposes assembler directives for CPU and code-size mode, selects alignment fill patterns, and provides register helper callbacks.

## Important APIs/Data Structures
The exported module is `yasm_x86_LTX_arch`, a `yasm_arch_module` populated with callbacks such as `x86_create`, `x86_destroy`, `x86_get_machine`, `x86_get_address_size`, `x86_set_var`, `x86_get_fill`, `x86_get_reg_size`, `x86_reggroup_get_reg`, `x86_reg_print`, and `x86_segreg_print`. The implementation operates on `yasm_arch_x86`, the `x86_machines` table, and the `x86_directives` table.

## Control Flow
`x86_create` validates the requested machine (`x86`, `amd64`, or `x32`) and parser (`nasm`, `tasm`, `gas`, or `gnu`), allocates `yasm_arch_x86`, enables all CPU feature bits by default, and initializes mode/address/parser flags. Directive callbacks update CPU feature masks or mode bits. Later assembler callbacks query mode/address size, choose fill-byte tables, print registers, resolve register groups, and dispatch x86-specific instruction and expression helpers through the module table.

## Dependencies
The file depends on `<util.h>`, `<libyasm.h>`, and `x86arch.h`. It calls memory helpers (`yasm_xmalloc`, `yasm_xfree`), diagnostics (`yasm_error_set`, `yasm_warn_set`), bit-vector helpers, value-parameter APIs, expression/intnum APIs, and x86 helper functions declared elsewhere such as `yasm_x86__parse_cpu`, `yasm_x86__parse_check_insnprefix`, and `yasm_x86__ea_create_expr`.

## Integration Points
`yasm_x86_LTX_arch` is the registration point consumed by Yasm's architecture loader. Parser frontends and object emitters reach x86 behavior through this callback table, while the assembly regression tests in this group exercise the resulting mode, parser, register, prefix, and encoding paths.

## Risks
Mode handling is central: incorrect `mode_bits`, `address_size`, or `default_rel` behavior changes many encodings. Fill-pattern tables must match assembler expectations for alignment tests. Register group bounds differ between 32-bit and 64-bit modes; accepting too many registers or printing the wrong name would corrupt diagnostics and generated assembly.

## Test/Build Signals
Build signals are successful compilation and linkage of the x86 module. Test signals include x86 NASM and GAS regression suites passing, especially alignment, register width, 16/32/64-bit mode, CPU feature, and RIP-relative tests.
