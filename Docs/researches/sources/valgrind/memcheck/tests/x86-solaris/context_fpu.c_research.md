# Research: sources/valgrind/memcheck/tests/x86-solaris/context_fpu.c

## Purpose
This test validates x87 floating-point register preservation and definedness through Solaris x86 signal delivery and return.

## Important APIs and Data Structures
It uses `ucontext_t`, `siginfo_t`, Solaris floating-point context storage under `uc_mcontext.fpregs.fp_reg_set.fpchip_state`, arrays `inhandler[8]` and `out[8]`, and inline x87 instructions such as `flds`, `fld1`, `fldt`, `fstps`, and `finit`.

## Control Flow
`main` pushes alternating defined `1.0` and undefined-zero float values onto the x87 stack, triggers SIGUSR1 via syscall trap, then stores the restored FP stack into `out`. The handler copies the incoming FP context, resets the live FP stack, and decodes saved 80-bit FP register images into `inhandler`.

## Dependencies
It depends on Solaris x86 signal context layout, x87 instruction behavior, `SYS_kill`, and Valgrind/VEX restoration of FP state after `finit` in the handler.

## Integration Points
This is part of the x86 Solaris context suite and is registered in `Makefile.am` with expected stdout/stderr files.

## Risks
Offsets into `fpchip_state` are ABI-specific and brittle. Compiler or assembler changes can affect x87 stack assumptions. The assertions intentionally read undefined values to provoke Memcheck behavior.

## Test/Build Signals
Passing behavior prints defined FP lanes in the handler and after return, while Memcheck reports expected undefined-value origins for the alternating lanes.
