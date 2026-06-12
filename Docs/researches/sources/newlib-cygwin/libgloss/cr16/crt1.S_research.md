# Research: sources/newlib-cygwin/libgloss/cr16/crt1.S

## Purpose

`crt1.S` is the CR16 startup routine linked into applications. It establishes runtime stack state, configures dispatch behavior, runs initialization hooks, registers finalization, calls user `main`, and forwards `main`'s return value to `exit`.

## Important APIs and Data Structures

- Exported symbols include `_start`, `_main`, `_atexit`, `_exit`, `__init`, `__fini`, `__STACK_START`, and `__ISTACK_START`.
- The code uses CR16 registers and register pairs including `sp`, `isp`, `cfg`, `ra`, `(r1,r0)`, `(r3,r2)`, `(r5,r4)`, and `(r4,r3)`.
- Conditional assembly branches on `__CR16CP__` for alignment and `__INT32__` for argument and return-value register conventions.

## Control Flow

Execution begins at `_start`. The routine loads the main stack pointer from `__STACK_START`, loads the interrupt stack pointer from `__ISTACK_START`, and sets the extended dispatch bit in the `cfg` register. It calls `__init`, registers `__fini` with `_atexit`, prepares zero `argc` and null `argv`, and branches to `_main`. If `_main` returns, the return value is moved into the expected argument register and execution branches to `_exit`.

## Dependencies

The linker script must define `__STACK_START` and `__ISTACK_START`. The C runtime must provide `_main`, `_atexit`, `_exit`, `__init`, and `__fini`. The assembler must accept CR16 instructions such as `movd`, `lprd`, `spr`, `lpr`, `bal`, and `br`, plus CR16 conditional assembly symbols.

## Integration Points

`Makefile.inc` builds this file into `crt1.o` for linking ahead of application code. It integrates with `crti.S` and `crtn.S` through the init/fini machinery, with libc through `_atexit`, and with the CR16 simulator or board runtime through `_exit`.

## Risks

Incorrect stack symbols or wrong register conventions will fail before C code starts. The commented-out BSS/data initialization call suggests this startup relies on linker or other runtime behavior for data setup. Argument passing is stubbed to zero/null, so hosted-style command-line argument support is absent. Changing the dispatch bit can affect trap table interpretation.

## Test and Build Signals

Signals include assembly success for both supported CR16 variants, a linked program entering `_main`, constructors running before `main`, destructors running through `_atexit`/`_exit`, and correct propagation of `main`'s return value to the low-level exit path.
