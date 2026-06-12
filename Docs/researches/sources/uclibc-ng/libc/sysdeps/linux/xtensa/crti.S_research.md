# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/crti.S

## Purpose

Supplies the opening fragments for Xtensa `.init` and `.fini` sections.

## Important APIs/Data Structures

Defines global `_init` and `_fini` section entries, emits ABI-specific prologue setup, and marks hidden `__init`/`__fini` labels used by linker-combined constructor/destructor code.

## Control Flow

The linker places this fragment before other init/fini section contributions, so runtime control enters here before executing appended constructor/destructor code.

## Dependencies

Depends on the ELF section linker order and Xtensa ABI prologue instructions.

## Integration Points

Integrates with `crtn.S`, startup files, and uClibc constructor/destructor support.

## Risks

Section ordering is the main risk: `crti.S` and `crtn.S` must bracket all intermediate `.init`/`.fini` code exactly.

## Test/Build Signals

Build signals are valid crt object generation and linked binaries whose init/fini sections have balanced prologue/epilogue code.
