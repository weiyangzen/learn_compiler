# Research: sources/newlib-cygwin/libgloss/cr16/crtn.S

## Purpose

`crtn.S` supplies the closing epilogues for CR16 `.init` and `.fini` sections. It completes the callable functions whose prologues are opened by `crti.S`.

## Important APIs and Data Structures

- Appends code to `.init`.
- Appends code to `.fini`.
- Uses the CR16 `popret ra` instruction to restore the return address and return.
- Emits object metadata through `.file` and `.ident`.

## Control Flow

When `_init` or `_fini` reaches the final linked fragment, execution arrives at the epilogue in this file. `popret ra` restores the saved return address and returns to the caller that invoked initialization or finalization.

## Dependencies

This file depends on `crti.o` having supplied the matching `push ra` prologue and on linker ordering that places `crtn.o` after all other `.init` and `.fini` fragments. The assembler must support CR16 section and return syntax.

## Integration Points

`Makefile.inc` builds and installs `crtn.o` with the CR16 startup objects. It integrates with compiler-provided constructor/destructor fragments and with `crt1.S`'s calls into initialization/finalization runtime hooks.

## Risks

Wrong link order can make the epilogue run before constructor or destructor fragments, or can leave the return address unbalanced. A mismatch with `crti.S` stack discipline would corrupt startup or shutdown control flow.

## Test and Build Signals

Signals include constructor/destructor tests returning normally, link maps showing `crtn.o` at the end of `.init` and `.fini`, and no startup/shutdown crashes caused by return-address stack imbalance.
