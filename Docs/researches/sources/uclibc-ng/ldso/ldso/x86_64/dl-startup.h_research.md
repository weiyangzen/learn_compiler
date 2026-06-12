# Research: sources/uclibc-ng/ldso/ldso/x86_64/dl-startup.h

## Purpose
Provides x86_64 dynamic-loader entry assembly and bootstrap relocation handling. It bridges kernel process entry to `_dl_start`, adjusts the initial stack when the loader is invoked directly, and jumps to the user program.

## Important APIs/Data Structures
Defines `_start`, `GET_ARGV`, `and inline PERFORM_BOOTSTRAP_RELOC. Bootstrap relocation handles R_X86_64_GLOB_DAT`, `R_X86_64_JUMP_SLOT`, `R_X86_64_DTPMOD64`, `R_X86_64_DTPOFF64`, `R_X86_64_TPOFF64`, `and R_X86_64_NONE`; relative relocation is noted as TODO in this macro.

## Control Flow
`_start` passes `%rsp` to `_dl_start`, stores the returned user entry in `%r12`, reads `_dl_skip_args`, adjusts argc/argv on the initial stack, passes `_dl_fini` in `%rdx` as required by the ABI, and jumps to the user entry. Bootstrap relocation switches on relocation type and writes early GOT/TLS values.

## Dependencies
Depends on x86_64 SysV process-entry ABI, `_dl_start`, `_dl_skip_args`, `_dl_fini`, `_dl_exit`, and RELA relocation records.

## Integration Points
Included by common ldso startup code for x86_64. Works with `x86_64/dl-sysdep.h` for dynamic/load address helpers and with `x86_64/elfinterp.c` after bootstrap.

## Risks
Initial-stack rewriting must preserve argc, argv, envp, and auxv layout. Bootstrap TLS relocations assume module 1 semantics for the loader. The commented relative-relocation case indicates that common startup must cover relative relocations elsewhere.

## Test/Build Signals
A dynamically linked x86_64 executable should start normally and via direct loader invocation. TLS access in the loader during startup is a useful regression signal.
